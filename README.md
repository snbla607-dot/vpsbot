# CatDev — Discord VPS Management Bot

CatDev is a Discord-based VPS/LXD management bot with a companion browser-based Web SSH interface.

## Features

### VPS and container management
- Create, list, restart, suspend, unsuspend, renew, and delete LXD containers
- Configure CPU, memory, and disk limits
- Expiration tracking, automatic suspension, and renewal handling
- VPS details, live resource statistics, processes, network information, uptime, and logs
- Assign existing containers and migrate VPS instances

### Users and administration
- VPS ownership, sharing, and ownership transfer
- Admin and owner management
- Whitelist and permission controls
- Suspension records and audit logs
- Port allocation and management
- Broadcast and maintenance controls

### Monitoring and Web SSH
- Host status, dashboards, charts, and resource views
- Browser-based Web SSH terminal
- Configurable Web SSH port, session lifetime, session limits, and PIN protection

### Reliability and security
- Configurable command timeouts and rate limits
- Container audits and database backups
- Role-based VPS access controls
- Safer defaults for container isolation and Web SSH access

> Feature availability depends on host configuration and the values in `.env`. LXD must be installed and initialized before container provisioning is available. Review firewall rules and do not expose Web SSH directly to the public internet without appropriate protection.

## Installation

Run the installer on a supported Ubuntu/Debian VPS as root:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/snbla607-dot/vpsbot/main/install.sh)
```

The interactive installer installs Python dependencies, downloads CatDev, asks for the Discord token and server settings, creates `/opt/catdev/.env` with private permissions, and configures the `vbot` systemd service.

## Install and initialize LXD

CatDev uses the LXD command-line client (`lxc`) to manage containers. Install LXD on the host VPS before creating containers.

### Ubuntu 22.04 / 24.04 (recommended)

Run as root:

```bash
apt update
apt install -y snapd
snap install lxd
```

Initialize LXD:

```bash
lxd init
```

Follow the prompts to configure a storage pool and a managed bridge network. For a basic single-host setup, the default storage pool and an LXD-managed bridge are suitable starting points. Choose storage and network settings that match your VPS provider and available disk space.

Verify the installation:

```bash
lxc version
lxc storage list
lxc network list
lxc list
```

If you are using a non-root Linux account to administer LXD, add it to the LXD group and then sign out and back in:

```bash
usermod -aG lxd YOUR_USERNAME
```

The CatDev installer runs its system service as root by default, so no group change is needed for that service. Do not run `lxd init` again on a host that already has a working LXD configuration unless you intend to change it.

### Important host notes

- LXD requires kernel and nesting support from your VPS provider. Some nested-virtualization or container-based VPS plans restrict the required features.
- Ensure the host has enough disk space and memory for the containers you plan to create.
- Do not expose the LXD Unix socket or remote API publicly.
- CatDev's configured storage pool name must match an existing pool. The default expected name is `default`; change `DEFAULT_STORAGE_POOL` in `/opt/catdev/.env` if yours differs.

## Configuration

The installer writes settings to:

```text
/opt/catdev/.env
```

To edit settings:

```bash
nano /opt/catdev/.env
systemctl restart vbot
```

Keep the file private. It contains the Discord bot token.

## Service management

```bash
systemctl status vbot
systemctl restart vbot
systemctl stop vbot
systemctl start vbot
journalctl -u vbot -f
```

To inspect recent errors:

```bash
journalctl -u vbot -n 100 --no-pager
```

## Per-VPS SSHX and Pinggy tunnels

Open `!manage`, choose a running VPS, then press **SSHX** or **Pinggy**. Each tunnel is started inside that selected LXC container, not on the host. The controls provide **Start**, **Stop**, and **Status**; a fresh public address is generated when a tunnel starts. Tunnel process IDs and logs are stored under `/run/catdev-tunnels` inside that guest.

- **SSHX:** CatDev installs the SSHX client inside the selected guest when needed and starts a shared browser terminal. Anyone with the generated link can access that terminal, so share it only with trusted people and stop it when finished.
- **Pinggy:** forwards only the guest's SSH port 22. The guest must already have an SSH server listening on port 22 and an SSH login method configured. CatDev does not enable root password login or weaken SSH authentication. Pinggy's free TCP endpoint may change each time the tunnel is restarted and may have provider time limits.

### Requirements inside existing running VPS containers

For SSHX, the selected guest needs outbound internet access and `curl`; CatDev attempts to install the SSHX client automatically.

For Pinggy on Ubuntu/Debian guests, install and start the SSH server inside each VPS that needs Pinggy:

```bash
apt update
apt install -y openssh-server
mkdir -p /run/sshd
ssh-keygen -A
(service ssh start || service sshd start)
ss -lntp | grep ':22'
```

Keep your existing SSH authentication secure. Do not enable password-based root login just to make the tunnel work. Use an SSH account and authentication method already configured for that VPS.

The bot service remains `vbot.service`; these per-VPS tunnel processes run inside guest containers and do not require host-level `sshx.service`, `pinggy.service`, or Cloudflared units. No public URL environment variables are required.

## Repository files

- `bot.py` — Discord bot application
- `webssh.html` — Web SSH frontend
- `.env.example` — example configuration template
- `install.sh` — interactive installer
- `README.md` — documentation

## Security

- Never commit `.env`, Discord tokens, private keys, or passwords.
- If a token is exposed, revoke it in the Discord Developer Portal and generate a new one.
- Keep `/opt/catdev/.env` private (`600` permissions).
- Protect Web SSH with a trusted reverse proxy, firewall, and HTTPS.
- Keep the host and LXD packages updated.
