# Disk Failure Runbook

## Symptoms

- SMART errors
- Filesystem read-only
- Data corruption warnings

## Steps

1. **Identify failed disk**
   ```bash
   lsblk
   smartctl -a /dev/sdX
   ```

2. **Replace disk**
   - Power off node
   - Swap disk
   - Power on

3. **Restore data**
   ```bash
   restic restore latest --repo /mnt/backup/restic --target /mnt/data
   ```

4. **Verify filesystem**
   ```bash
   fsck /dev/sdX1
   ```
