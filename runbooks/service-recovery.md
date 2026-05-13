# Service Recovery Runbook

## Generic Service Recovery

1. Check service status: `docker ps`
2. Check logs: `docker logs container_name`
3. Restart: `docker compose restart`
4. If corrupted, remove and recreate:
   ```bash
   docker compose down -v
   docker compose up -d
   ```
5. Restore from backup if needed
