# Network Configuration

## Router Setup

1. Reserve DHCP IPs for all lab devices by MAC address
2. Forward port 443 to ZimaBoard (192.168.1.40) for Traefik
3. Enable UPnP if needed for some services

## DNS

Using Pi-hole on ZimaBoard (planned):
- Block ads network-wide
- Local DNS records for services

## Port Forwarding

| External Port | Internal IP | Internal Port | Service |
|---------------|-------------|---------------|---------|
| 443 | 192.168.1.40 | 443 | Traefik HTTPS |
| 22 | 192.168.1.10 | 22 | SSH (optiplex-01) |
