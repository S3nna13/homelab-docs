# MLflow

ML experiment tracking.

## Docker Compose

```yaml
services:
  mlflow:
    image: ghcr.io/mlflow/mlflow:latest
    ports:
      - "5000:5000"
    volumes:
      - mlflow-data:/mlflow
    command: mlflow server --host 0.0.0.0
    restart: unless-stopped

volumes:
  mlflow-data:
```
