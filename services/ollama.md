# Ollama

Local LLM inference server.

## Docker Compose

```yaml
services:
  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama-data:/root/.ollama
    restart: unless-stopped
    # For NVIDIA GPU:
    # runtime: nvidia
    # environment:
    #   - NVIDIA_VISIBLE_DEVICES=all

volumes:
  ollama-data:
```

## Common Issues

- **Out of memory:** Use smaller models or quantizations
- **Slow inference:** Ensure GPU passthrough is working

## Update

```bash
docker compose pull && docker compose up -d
```
