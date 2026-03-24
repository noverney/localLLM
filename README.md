# Local vLLM Server

Self-hosted OpenAI-compatible inference server using vLLM, Docker Compose, NVIDIA Container Toolkit, and Nginx.

## Requirements

- Linux host with NVIDIA GPU
- NVIDIA driver installed and working
- Docker installed
- NVIDIA Container Toolkit installed and configured for Docker

## Repository layout

```
.
├── compose.yml
├── .env.example
├── README.md
└── nginx/
    └── default.conf
```

## Host setup

### Verify GPU is visible on the host

```bash
nvidia-smi
```

### Install NVIDIA Container Toolkit

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

### Configure Docker for the NVIDIA runtime

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### Verify Docker GPU access

```bash
docker run --rm --gpus all nvidia/cuda:12.9.0-base-ubuntu24.04 nvidia-smi
```

## Project setup

Copy the environment file and fill in your values:

```bash
cp .env.example .env
```

Edit `.env` and set:

| Variable | Description |
|---|---|
| `HUGGING_FACE_HUB_TOKEN` | Your Hugging Face access token |
| `VLLM_MODEL` | Model ID on Hugging Face (e.g. `Qwen/Qwen3-14B`) or a local path |
| `VLLM_MAX_MODEL_LEN` | Maximum context length in tokens (e.g. `32768`) |

## Start the stack

```bash
docker compose up -d
```

## Check logs

```bash
docker logs -f vllm
docker logs -f nginx-vllm
```

## Test the API through Nginx

### List available models

```bash
curl http://localhost/v1/models
```

### Chat completion

```bash
curl http://localhost/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen3-14B",
    "messages": [
      {"role": "user", "content": "Say hello in one sentence."}
    ]
  }'
```

## Stop the stack

```bash
docker compose down
```

## Architecture notes

- **vLLM** serves an OpenAI-compatible HTTP API on port 8000 inside the Compose network. It is bound to `127.0.0.1:8000` on the host so it is not directly exposed publicly.
- **Nginx** is the public entry point on port 80 and reverse-proxies all requests to the internal vLLM service.
- Model weights are cached in `~/.cache/huggingface` on the host to avoid repeated downloads.
- GPU access is granted to the vLLM container via Docker Compose device reservations (`deploy.resources.reservations.devices`).

## Optional next steps

Once the base setup works, consider these improvements:

- Add HTTP basic auth or another auth layer in Nginx
- Switch to HTTPS with a domain and TLS certificates
- Pin the vLLM image to a specific version instead of `latest`
- Add [Open WebUI](https://github.com/open-webui/open-webui) as a chat UI service in the same Compose stack
- Mount a local model directory instead of downloading from Hugging Face