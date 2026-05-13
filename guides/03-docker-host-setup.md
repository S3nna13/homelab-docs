# Docker Host Setup

## Install Docker

```bash
# Add Docker repo
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# Install Docker Compose
sudo apt install docker-compose-plugin -y

# Verify
docker --version
docker compose version
```

## Install Portainer

```bash
docker volume create portainer_data
docker run -d -p 9000:9000 --name portainer   --restart=unless-stopped   -v /var/run/docker.sock:/var/run/docker.sock   -v portainer_data:/data   portainer/portainer-ce:latest
```

Access at http://192.168.1.10:9000

## Storage

Mount external storage for persistent data:
```bash
sudo mkdir /mnt/data
sudo mount /dev/sdb1 /mnt/data
# Add to /etc/fstab for persistence
```
