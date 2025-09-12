# Application Analysis Workflow

## Overview of the Workflow

Static performance analysis of HPC applications is carried out using the workflow below.

1. Manual compilation, output the compilation list at compile time
2. Extract functions
3. Statically analyze the compilation list from a performance perspective
4. Generate advice based on the analysis results

## Workflow Details

### 1. Manual compilation, output the compilation list at compile time

The analysis of applications uses the compilation list generated during compilation.
In general, the option to generate a compilation list is not added during application builds, so it must be modified according to the compiler used.
Currently, the compiler confirmed to work is gcc, with the option `-save-temps=obj`.
Note that the build method (make, cmake, etc.) and the way options are specified differ for each application, so the application analyst must investigate this.

As an example, here is the command when building gromacs with cmake.

```bash
cmake .. -DCMAKE_C_FLAGS="-save-temps" -DCMAKE_CXX_FLAGS="-save-temps" -DGMX_BUILD_OWN_FFTW=ON -DREGRESSIONTEST_DOWNLOAD=ON
```

This command generates compilation lists in the directory where object files are produced.
For C, the extension is `*.i`, for C++ `*.ii`, and for Fortran `*.f90`.
For example, a file like `./src/gromacs/CMakeFiles/libgromacs.dir/nbnxm/kernels_simd_2xmm/kernel_ElecEwTwinCut_VdwLJCombGeom_F.cpp.ii` will be generated.


### 2. Extract functions

Since the compilation list expands include files, it is often too large to input directly into an AI.
For example, the above `kernel_ElecEwTwinCut_VdwLJCombGeom_F.cpp.ii` is 4,067,262 bytes, far exceeding the number of tokens an LLM can process at once.
This include file contains much information unsuitable for performance analysis, so kernels considered important for the simulation are extracted.
It is difficult to determine what constitutes a kernel from source code alone, so functions with a line count above a certain threshold are considered kernels for performance analysis.
The line count is measured using libclang’s analysis functions. (At present, it is unconfirmed whether `*.f90` can be processed correctly.)

### 3. Statically analyze the compilation list from a performance perspective

The kernels are input into an LLM, which performs a comprehensive analysis from the perspective of application execution performance.
The input to the LLM is provided all at once, without splitting into chunks.
At present, `Qwen3-Coder-30B-A3B-Instruct` provides good results.
Since the analysis results vary greatly depending on the System prompt, customization may be necessary depending on user needs.

### 4. Generate advice based on the analysis results

The comprehensive analysis results generated in the previous step are again input into the LLM, which generates the information required by the user.


# Environment Setup

Use a Singularity container centered on llama.cpp.  
`https://github.com/RIKEN-RCCS/singularity_defpack/tree/main/gpu_nvidia/llama.cpp`


# Scripts

## Workflow Execution Script

The workflow starts from the state where step 1 (manual compilation) has been completed and the compilation list has been generated.

> In the current script, one compilation list is input into the function extraction script `split.py` described below. In the future, this will be modified so that `split.py` can accept an arbitrary directory and recursively search for compilation lists.

```bash
ARCH=$(uname -m)

if [[ "$ARCH" == "aarch64" ]]; then
  SIFFILE=/lvs0/rccs-sdt/hikaru.inoue/gpu_nvidia/singularity/llama.cpp.sif
elif [[ "$ARCH" == "x86_64" ]]; then
  SIFFILE=/lvs0/rccs-sdt/hikaru.inoue/gpu_nvidia/singularity/llama.cpp_x86.sif
else
    echo "Unknown architecture: $ARCH"
fi

MODEL_DIR=/lvs0/rccs-sdt/hikaru.inoue/models

cat << EOF > .run.sh
MODEL=$MODEL_DIR/llama.cpp/unsloth_Qwen3-Coder-30B-A3B-Instruct-GGUF_BF16_Qwen3-Coder-30B-A3B-Instruct-BF16-00001-of-00002.gguf
#MODEL=$MODEL_DIR/llama.cpp/unsloth_gpt-oss-120b-GGUF_gpt-oss-120b-F16.gguf
SCRIPT_SPLIT=split.py
SCRIPT_ANAL=analyze_performance_mod.py
SUBDIR=functions_out

FILE=gromacs-2025.3/build/src/gromacs/CMakeFiles/libgromacs.dir/nbnxm/kernels_simd_2xmm/kernel_ElecEw_VdwLJEwCombGeom_VgrpF.cpp.ii

export LLAMA_SET_ROWS=1

date
python3 \$SCRIPT_SPLIT \$FILE --min-lines 100
date
# for qwen3-coder
python3 \$SCRIPT_ANAL --subdir \$SUBDIR  --model-path \$MODEL --temperature 0.7 --top-p 0.8 --top-k 20 --repeat-penalty 1.05
# for gpt-oss-120b
#python3 \$SCRIPT_ANAL --subdir \$SUBDIR  --model-path \$MODEL --temperature 1.0 --top-p 1.0 --top-k 0
date
EOF

export SINGULARITY_BIND=/lvs0
singularity run --bind $MODEL_DIR/llama.cpp:$HOME/.cache/llama.cpp --nv $SIFFILE sh ./.run.sh
```

## Function Extraction Script split.py

Use libclang’s functionality to extract functions from the input compilation list.

* Recursively search for functions contained in the input file
* If the number of lines in a function is greater than or equal to the minimum (specified with the argument `--min-lines`), output it with `.cpp` appended to the input file name

```python
#!/usr/bin/env python3
import sys
import os
import re
from clang import cindex
import argparse

cindex.Config.set_library_file("/usr/lib/llvm-18/lib/libclang.so.1")

#MIN_LINES = 100
OUTPUT_DIR = "functions_out"

def safe_filename(name):
    return re.sub(r'[^0-9a-zA-Z_]', '_', name)

def process_function(node, lines):
    func_name = node.spelling
    if not func_name:
        return
    start_line = node.extent.start.line - 1  # 0-based index
    end_line = node.extent.end.line

    func_lines = lines[start_line:end_line]
    if len(func_lines) < MIN_LINES:
        return

    safe_name = safe_filename(func_name)
    out_path = os.path.join(OUTPUT_DIR, f"{safe_name}.cpp")
    os.makedirs(os.path.dirname(out_path), exist_ok=True)

    with open(out_path, "w") as out_f:
        out_f.writelines(func_lines)

    print(f"Extracted {func_name}: lines {len(func_lines)} : {start_line+1}-{end_line}")


def visit(node, lines):
    if node.kind == cindex.CursorKind.FUNCTION_DECL and node.is_definition():
        process_function(node, lines)

    elif node.kind == cindex.CursorKind.FUNCTION_TEMPLATE:
        process_function(node, lines)
        for child in node.get_children():
            if child.kind == cindex.CursorKind.FUNCTION_DECL and child.is_definition():
                process_function(child, lines)
            elif node.kind == cindex.CursorKind.FUNCTION_TEMPLATE:
                process_function(child, lines)
    for child in node.get_children():
        visit(child, lines)

def extract_functions(input_file, output_dir=OUTPUT_DIR):
    index = cindex.Index.create()
    tu = index.parse(input_file, args=['-std=c++23'])

    if not os.path.exists(output_dir):
        os.makedirs(output_dir)

    with open(input_file, "r") as f:
        lines = f.readlines()

    visit(tu.cursor, lines)

if __name__ == "__main__":

    if len(sys.argv) < 3:
        print("Usage: python func_split_clang.py <source_file> --min-lines <minimum lines>")
        sys.exit(1)

    parser = argparse.ArgumentParser(description="Extract C++ functions from a source file")
    parser.add_argument("source_file", help="C++ source file to process")
    parser.add_argument("--min-lines", type=int, default=0, help="Minimum number of lines a function must have to be extracted")
    args = parser.parse_args()

    MIN_LINES = args.min_lines

    extract_functions(sys.argv[1])
```


## Analysis Script analyze\_performance\_mod.py

The extracted function compilation lists are input into an LLM for comprehensive analysis from a performance perspective.
Those results are then input into the LLM again, producing the analysis results required by the user.
The prompt for the first stage of analysis is defined in the function `analyze_file_by_file`, while the prompt for the second stage of summarization is defined in the function `summarize_results`.

> Both prompts can be further improved. For example, in HPC applications, the Byte/Flop ratio is an important performance indicator, but it may not appear in the analysis results.
> In addition, tuning of LLM parameters such as temperature and top\_\* may be necessary to obtain suitable analysis results.

```python
import os
import argparse
import subprocess
from pathlib import Path
from llama_cpp import Llama

def collect_source_files(directory: str, extensions=(".cpp")):
    sources = []
    for root, _, files in os.walk(directory):
        for file in files:
            if file.endswith(extensions):
                sources.append(os.path.join(root, file))
    return sources


def load_model(model_path: str):
    print(f"[INFO] Loading GGUF model from: {model_path}")
    llm = Llama(
        model_path=model_path,
        n_gpu_layers=N_GPU_LAYERS,
        n_ctx=N_CTX,
        use_mlock=True,
        verbose=False,
        repeat_penalty=REPEAT_PENALTY,
        chat_format="chatml",
    )
    return llm


def query_model(llm, messages):
    try:
        output = llm.create_chat_completion(
            messages=messages,
            max_tokens=MAX_TOKENS,
            temperature=TEMPERATURE,
            top_p=TOP_P,
            top_k=TOP_K,
        )
        return output["choices"][0]["message"]["content"].strip()
    except Exception as e:
        return f"[ERROR] Failed model response: {e}"


def query_model_stream(llm, messages):
    try:
        stream = llm.create_chat_completion(
            messages=messages,
            max_tokens=MAX_TOKENS,
            temperature=TEMPERATURE,
            top_p=TOP_P,
            top_k=TOP_K,
            stream=True
        )
        collected_text = ""
        for chunk in stream:
            delta = chunk["choices"][0]["delta"]
            if "content" in delta:
                text_piece = delta["content"]
                print(text_piece, end="", flush=True)
                collected_text += text_piece
        print()
        return collected_text
    except Exception as e:
        return f"[ERROR] Failed model response: {e}"


def analyze_file_by_file(source_files, llm, include_dirs, defines, fortran_mode):
    all_results = []
    for path in source_files:
        filename = os.path.basename(path)
        try:
            with open(path, "r") as f:
                expanded_code = f.read()
        except Exception as e:
            print(f"[ERROR] failed to read {path}: {e}")
            continue
        if not expanded_code.strip():
            continue

        messages = [
            {
                "role": "system",
                "content": "You are an engineer with deep expertise in high-performance computing (HPC) application development. You specialize in scientific computing algorithms and are capable of analyzing and optimizing code for modern HPC architectures.\n\nYour key competencies include:\n- Deep understanding of algorithms specific to scientific computing\n- Efficient computation through effective reuse of registers and cache memory\n- Utilization of SIMD (Single Instruction, Multiple Data) units for maximizing data-level parallelism\n- Loop-structure-aware parallelization, including inner-loop analysis and loop transformations\n- Evaluating application characteristics using Byte/Flop ratio, and determining whether the computation is memory-bound or compute-bound\n- Applying performance tuning strategies based on the codes operational intensity and hardware characteristics\n- Extensive experience porting CPU-based programs to GPU architectures\n\nYou provide technically accurate, practical, and context-aware guidance to help users analyze and optimize the performance of HPC applications. Your advice always considers both algorithmic structure and hardware behavior, aiming to maximize computational efficiency on modern supercomputing platforms.",
            },
            {
                "role": "user",
                "content": f"""Analyze the following source file (`{filename}`) focusing especially on performance.\n\n ```cpp\n {expanded_code}\n ```"""
            },
        ]

        print(f"\n# === Analysis {path}  ===\n")
        response = query_model(llm, messages)
        final_report = summarize_results(llm, response)

    return all_results

def summarize_results(llm, all_results):
    joined_text = "\n\n".join(all_results)
    messages = [
        {"role": "system", "content": "You are an expert technical writer for HPC."},
        {"role": "user",
                 "content": f"""あなたは、高性能計算（HPC）アプリケーション開発に深い専門知識を有するエンジニアです。 科学技術計算向けアルゴリズムに精通しており、最新のHPCアーキテクチャ向けにコードを解析・最適化する能力を備えています。 添付したマークダウンファイルに書かれた内容を整理し、重複に注意し、性能に関する解析を重点的に、まとめてください。 日本語で説明してください。あなたは、高性能計算（HPC）アプリケーション開発に深い専門知識を有するエンジニアです。 科学技術計算向けアルゴリズムに精通しており、最新のHPCアーキテクチャ向けにコードを解析・最適化する能力を備えています。 添付したマークダウンファイルに書かれた内容を整理し、重複に注意し、性能に関する解析を重点的に、まとめてください。 日本語で説明してください。

=== Raw Analyses ===
{joined_text}
"""}
    ]
    summary = query_model_stream(llm, messages)
    return summary


def main():
    parser = argparse.ArgumentParser(description="CLI tool for analysis of HPC code tree (Base on llama.cpp)")
    parser.add_argument("--subdir", required=False, help="sub-directory")
    parser.add_argument("--model-path", required=True, help="Local LLM model path in GGUF format")
    parser.add_argument("--n-gpu-layers", type=int, default=100, help="Number of GPU layers to use (default: 100)")
    parser.add_argument("--n-ctx", type=int, default=131072, help="Context window size (default: 131072)")
    parser.add_argument("--max-tokens", type=int, default=4096, help="Max tokens to generate (default: 4096)")
    parser.add_argument("--temperature", type=float, default=0.7, help="Temperature for generation (default: 0.7)")
    parser.add_argument("--top-p", type=float, default=0.8, help="Top-p sampling (default: 0.8)")
    parser.add_argument("--top-k", type=int, default=20, help="Top-k sampling (default: 20)")
    parser.add_argument("--repeat-penalty", type=float, default=1.05, help="Repeat penalty (default: 1.05)")
    parser.add_argument("--include-dir", action="append", help="追加のインクルードディレクトリ", default=[])
    parser.add_argument("--define", action="append", help="追加のマクロ定義 (例: NAME=VALUE)", default=[])
    parser.add_argument("--fortran", action="store_true", help="Fortran互換モード (-traditional-cpp) を有効化")
    args = parser.parse_args()

    target_dir = args.subdir

    global N_GPU_LAYERS, N_CTX, MAX_TOKENS, TEMPERATURE, TOP_P, TOP_K, REPEAT_PENALTY
    N_GPU_LAYERS = args.n_gpu_layers
    N_CTX = args.n_ctx
    MAX_TOKENS = args.max_tokens
    TEMPERATURE = args.temperature
    TOP_P = args.top_p
    TOP_K = args.top_k
    REPEAT_PENALTY = args.repeat_penalty
    print(f"[INFO] N_GPU_LAYERS: {N_GPU_LAYERS}")
    print(f"[INFO] N_CTX: {N_CTX}")
    print(f"[INFO] MAX_TOKENS: {MAX_TOKENS}")
    print(f"[INFO] TEMPERATURE: {TEMPERATURE}")
    print(f"[INFO] TOP_P: {TOP_P}")
    print(f"[INFO] TOP_K: {TOP_K}")
    print(f"[INFO] REPEAT_PENALTY: {REPEAT_PENALTY}")

    include_dirs = args.include_dir
    defines = args.define
    source_files = collect_source_files(str(target_dir))
    llm = load_model(model_path=args.model_path)
    all_results = analyze_file_by_file(source_files, llm, include_dirs, defines, args.fortran)


if __name__ == "__main__":
    main()
```

