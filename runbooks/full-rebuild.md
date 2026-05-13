# Full Rebuild Runbook

## Scenario

Complete homelab rebuild from bare metal.

## Steps

1. **Reinstall OS on all nodes**
   - Follow [01-initial-setup](../guides/01-initial-setup.md)

2. **Configure network**
   - Follow [02-network-configuration](../guides/02-network-configuration.md)

3. **Install Docker**
   - Follow [03-docker-host-setup](../guides/03-docker-host-setup.md)

4. **Restore from backup**
   ```bash
   restic restore latest --repo /mnt/backup/restic --target /mnt/data
   ```

5. **Start services**
   ```bash
   cd ~/docker-compose-collection
   docker compose -f ai-stack/ollama-webui/docker-compose.yml up -d
   docker compose -f monitoring/grafana-prometheus/docker-compose.yml up -d
   ```

6. **Verify**
   - Check all services in Portainer
   - Verify Grafana dashboards
   - Test Ollama inference
