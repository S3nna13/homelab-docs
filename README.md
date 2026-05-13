# homelab-docs

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Comprehensive documentation of a personal homelab infrastructure for learning and AI development.

## Architecture

```mermaid
graph TD
    Internet --> Router --> Switch
    Switch --> Optiplex1
    Switch --> Optiplex2
    Switch --> MSI
    Switch --> MacBook
    Switch --> ZimaBoard
    Switch --> Jetson
```

## Hardware

| Device | Role | Specs | OS |
|--------|------|-------|-----|
| Dell Optiplex 1 | Docker Host Primary | i5-10500T, 32GB RAM | Ubuntu 24.04 |
| Dell Optiplex 2 | Docker Host Secondary | i5-10500T, 32GB RAM | Ubuntu 24.04 |
| MSI Laptop | Dev Workstation | i7-11800H, 64GB RAM | Windows 11 / WSL2 |
| MacBook Pro | Primary Workstation | M3 Pro, 36GB RAM | macOS 15 |
| ZimaBoard | Always-On Services | Celeron N5105, 8GB RAM | Ubuntu 24.04 |
| Jetson Orin | AI Inference | ARM, 32GB RAM | JetPack 6 |

## Services

- **Ollama** — Local LLM inference
- **Open WebUI** — Chat interface
- **ChromaDB** — Vector database
- **MLflow** — Experiment tracking
- **Portainer** — Docker management
- **Uptime Kuma** — Service monitoring
- **Traefik** — Reverse proxy

## Documentation Index

| Doc | Description |
|-----|-------------|
| [guides/01-initial-setup](guides/01-initial-setup.md) | OS installation and hardening |
| [guides/02-network-configuration](guides/02-network-configuration.md) | Router, DNS, port forwarding |
| [guides/03-docker-host-setup](guides/03-docker-host-setup.md) | Docker, Portainer, storage |
| [guides/04-ollama-setup](guides/04-ollama-setup.md) | LLM serving and Open WebUI |
| [guides/05-monitoring-setup](guides/05-monitoring-setup.md) | Prometheus + Grafana |
| [guides/06-backup-strategy](guides/06-backup-strategy.md) | Backups and recovery |
| [runbooks/full-rebuild](runbooks/full-rebuild.md) | Complete rebuild procedure |
| [runbooks/disk-failure](runbooks/disk-failure.md) | Disk replacement |
| [runbooks/service-recovery](runbooks/service-recovery.md) | Service restoration |
| [decisions/adr-001](decisions/adr-001-hardware-selection.md) | Hardware selection rationale |

## Goals

- [x] Deploy local LLM infrastructure
- [x] Set up monitoring and alerting
- [ ] Build MLOps pipeline
- [ ] Implement automated backups
- [ ] Deploy personal cloud services

## License

MIT License — see [LICENSE](LICENSE)
