# Backup Strategy

## Local Backups

Using restic to external USB drive:
```bash
restic init --repo /mnt/backup/restic
restic backup /mnt/data --repo /mnt/backup/restic
```

## Automated Schedule

Cron job on optiplex-01:
```bash
0 2 * * * restic backup /mnt/data --repo /mnt/backup/restic
0 3 * * 0 restic forget --keep-weekly 4 --keep-monthly 12 --repo /mnt/backup/restic
```

## Off-Site

Planned: Backblaze B2 sync for critical data.
