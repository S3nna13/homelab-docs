# Ollama Setup

## Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

## GPU Passthrough (Jetson)

On Jetson Orin with JetPack 6:
```bash
# Ollama uses CUDA automatically on Jetson
ollama serve
```

## Pull Models

```bash
ollama pull llama3.1:8b
ollama pull phi3:medium
ollama pull nomic-embed-text
```

## Open WebUI

```bash
docker run -d -p 8080:8080 --add-host=host.docker.internal:host-gateway   -v open-webui:/app/backend/data   --name open-webui --restart always   ghcr.io/open-webui/open-webui:main
```

Access at http://192.168.1.10:8080
