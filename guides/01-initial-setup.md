# Initial Setup

## OS Installation

### Dell Optiplex Nodes

1. Download Ubuntu 24.04 Server ISO
2. Create bootable USB with Rufus (Windows) or dd (macOS/Linux)
3. Boot from USB, select "Install Ubuntu Server"
4. Configure:
   - Hostname: optiplex-01 / optiplex-02
   - User: christien
   - Disk: Use entire disk with LVM
   - SSH: Install OpenSSH server
5. After install, update:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

## Initial Hardening

```bash
# Disable password auth, use key only
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh

# Install fail2ban
sudo apt install fail2ban -y
sudo systemctl enable fail2ban

# Set static IP
sudo nano /etc/netplan/00-installer-config.yaml
```

Netplan example:
```yaml
network:
  ethernets:
    eno1:
      dhcp4: no
      addresses: [192.168.1.10/24]
      gateway4: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
  version: 2
```

```bash
sudo netplan apply
```
