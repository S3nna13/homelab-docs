# Hardware Inventory

| Hostname | Role | CPU | RAM | Storage | OS | IP Address | Location | Notes |
|----------|------|-----|-----|---------|----|------------|----------|-------|
| optiplex-01 | Docker Host Primary | i5-10500T | 32GB | 1TB NVMe | Ubuntu 24.04 | 192.168.1.10 | Office | Main compute |
| optiplex-02 | Docker Host Secondary | i5-10500T | 32GB | 1TB NVMe | Ubuntu 24.04 | 192.168.1.11 | Office | Monitoring stack |
| msi-laptop | Dev Workstation | i7-11800H | 64GB | 2TB NVMe | Windows 11 / WSL2 | 192.168.1.20 | Mobile | Portable dev |
| macbook-pro | Primary Workstation | M3 Pro | 36GB | 1TB SSD | macOS 15 | 192.168.1.30 | Desk | Daily driver |
| zimaboard | Always-On Services | Celeron N5105 | 8GB | 256GB SSD | Ubuntu 24.04 | 192.168.1.40 | Closet | Reverse proxy, tunnel |
| jetson-orin | AI Inference | ARM Cortex-A78AE | 32GB | 256GB NVMe | JetPack 6 | 192.168.1.50 | Office | LLM inference |
