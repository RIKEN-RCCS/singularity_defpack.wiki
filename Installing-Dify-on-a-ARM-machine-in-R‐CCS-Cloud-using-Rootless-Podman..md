# Environment Setup (Root Operation)

Install the packages `podman-docker` and `podman-plugin`. 
`podman-docker` emulates the Docker command using Podman, and `podman-plugin` provides additional plugins for Podman such as volume and network support.
```bash
dnf install -y podman-docker podman-plugins
```

Install Docker Compose into `/usr/local/bin`. Adjust the URL as needed depending on the latest release version and the target system. In this example, install v2.39.2 for ARM.
```bash
curl -SL https://github.com/docker/compose/releases/download/v2.39.2/docker-compose-linux-aarch64 -o /usr/local/bin/docker-compose
```

Grant execute permission to Docker Compose.
```bash
chmod +x /usr/local/bin/docker-compose
```

Start the Podman socket service required for Docker Compose.
```bash
sudo systemctl start podman.socket
```

To start at system boot, configure as follows。
```bash
sudo systemctl enable podman.socket
```

# Installing dify

## Check Environment

Verify the installation of Docker Compose.
```
$ docker-compose version
Docker Compose version v2.39.2
```

Start the Podman socket service.
```
$ systemctl --user stop podman.socket
$ systemctl --user start podman.socket
```

Check the socket path (the value of Listen) and verify whether it exists.
```
$ systemctl --user status podman.socket
● podman.socket - Podman API Socket
     Loaded: loaded (/usr/lib/systemd/user/podman.socket; enabled; preset: disabled)
     Active: active (listening) since Tue 2025-09-02 20:14:01 JST; 2min 7s ago
      Until: Tue 2025-09-02 20:14:01 JST; 2min 7s ago
   Triggers: ● podman.service
       Docs: man:podman-system-service(1)
     Listen: /run/user/1599/podman/podman.sock (Stream)
     CGroup: /user.slice/user-1599.slice/user@1599.service/app.slice/podman.socket
$ ls -l /run/user/1599/podman/podman.sock
srw-rw---- 1 hikaru.inoue hikaru.inoue 0 Sep  2 21:15 /run/user/1599/podman/podman.sock
```

## Downloading dify

Clone the dify environment from GitHub.
```
git clone https://github.com/langgenius/dify.git
cd dify/docker
```

## Edit Configuration Files

### .env

Copy the environment configuration file .env.example to .env.
```bash
cp .env.example .env
```

Since ports below 1024 cannot be used, change the port number.
```diff
--- .env.example        2025-09-02 20:59:38.000000000 +0900
+++ .env        2025-09-03 08:56:04.000000000 +0900
@@ -1120,8 +1120,8 @@
 # ------------------------------
 # Docker Compose Service Expose Host Port Configurations
 # ------------------------------
-EXPOSE_NGINX_PORT=80
-EXPOSE_NGINX_SSL_PORT=443
+EXPOSE_NGINX_PORT=8080
+EXPOSE_NGINX_SSL_PORT=8443

 # ----------------------------------------------------------------------------
 # ModelProvider & Tool Position Configuration
```

### docker-compose.yaml

#### Configuration for running ollama locally

* Add the Ollama endpoint http://ollama:11434/v1 to the API service section.
* Create a new Ollama section, specifying the container name, model location, and other relevant settings.

#### Data Mount Configuration

* In rootless Podman, directly mounting a host directory can cause services inside the container (e.g., Postgres, Redis) to fail when trying to change UID/GID, resulting in a `chown: Operation not permitted` error.
* As a workaround, use named volumes such as `db_data` and `redis-data`.

### Changes to the docker-compose.yaml file:

```diff
--- docker-compose.yaml.bak     2025-09-02 20:59:38.000000000 +0900
+++ docker-compose.yaml 2025-09-03 15:00:57.000000000 +0900
@@ -596,6 +596,7 @@
       PLUGIN_REMOTE_INSTALL_PORT: ${EXPOSE_PLUGIN_DEBUGGING_PORT:-5003}
       PLUGIN_MAX_PACKAGE_SIZE: ${PLUGIN_MAX_PACKAGE_SIZE:-52428800}
       INNER_API_KEY_FOR_PLUGIN: ${PLUGIN_DIFY_INNER_API_KEY:-QaHbTe77CtuXmsfyhR7+vRjI/+XbV1AaFy691iy+kGDv2Jvy0/eAh8Y1}
+      OLLAMA_BASE_URL: "http://ollama:11434/v1"
     depends_on:
       db:
         condition: service_healthy
@@ -696,7 +697,7 @@
                -c 'maintenance_work_mem=${POSTGRES_MAINTENANCE_WORK_MEM:-64MB}'
                -c 'effective_cache_size=${POSTGRES_EFFECTIVE_CACHE_SIZE:-4096MB}'
     volumes:
-      - ./volumes/db/data:/var/lib/postgresql/data
+      - db_data:/var/lib/postgresql/data
     healthcheck:
       test: [ 'CMD', 'pg_isready', '-h', 'db', '-U', '${PGUSER:-postgres}', '-d', '${POSTGRES_DB:-dify}' ]
       interval: 1s
@@ -711,7 +712,7 @@
       REDISCLI_AUTH: ${REDIS_PASSWORD:-difyai123456}
     volumes:
       # Mount the redis data directory to the container.
-      - ./volumes/redis/data:/data
+      - redis-data:/data
     # Set the redis password when startup redis server.
     command: redis-server --requirepass ${REDIS_PASSWORD:-difyai123456}
     healthcheck:
@@ -1306,6 +1307,17 @@
     restart: always
     volumes:
       - ./volumes/unstructured:/app/data
+  ollama:
+    image: ollama/ollama:latest
+    container_name: ollama
+    environment:
+      - OLLAMA_MODELS=/data/models
+    ports:
+      - "11434:11434"
+    restart: always
+    user: "${UID}:${GID}"
+    volumes:
+      - /lvs0/rccs-sdt/hikaru.inoue/models:/data/models

 networks:
   # create a network between sandbox, api and ssrf_proxy, and can not access outside.
@@ -1321,3 +1333,5 @@
 volumes:
   oradata:
   dify_es01_data:
+  db_data:
+  redis-data:
```

## Startup
Start the Docker container.
```bash
docker-compose up -d
```

# Basic Operations

## SSH Port Forwarding
Perform SSH port forwarding to access the server running Dify from your local PC.
```bash
ssh -L 8080:qc-gh200-07:8080 [user name]@login.cloud.r-ccs.riken.jp -i [path to secret key]
```

## Access from Browser
Access `localhost:8080` from your local PC’s browser and register an account on the first login.

### Local LLM Configuration
* From the Settings menu, select **Model Provider**, choose **OpenAI-API-compatible**, and click the **Install** button.
* Configure Ollama
  * Authorization Name: ollama
  * Model Type: LLM
  * Model Name: gpt-oss:20b (Specify the model name that has been pulled with Ollama)
  * API endpoint URL: http://ollama:11434/v1
  * Model context size: 4096

## Chat Flow Example

* Select **Studio** and click **Create from Blank**.
* Enter **App Name & Icon** and click **Create**.
* Three nodes will appear: **Start**, **LLM**, and **ANSWER**.
* Click **LLM** and configure the following:

  * **MODEL**: `gpt-oss:20`
  * **CONTEXT**: `Start/(x)sys.query`
  * **SYSTEM**: Instructions for the LLM
  * Use **Preview** to test the functionality.

![dify](https://github.com/user-attachments/assets/10ab283d-5509-45ee-996e-6ce0e9b07d48)

