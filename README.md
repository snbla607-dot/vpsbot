# Sanity — Discord VPS Management Bot

Sanity is a Discord-based VPS/LXC management bot with a companion Web SSH interface.

## Features

### VPS lifecycle and resources
- Create, list, restart, suspend, unsuspend, renew, and delete VPS/LXC containers
- Configure CPU, RAM, and disk resources
- Expiration dates, automatic suspension, and renewal handling
- VPS information, live statistics, processes, network details, uptime, and logs
- Assign existing containers and migrate VPS instances

### Users, access, and administration
- VPS ownership, sharing, and ownership transfer
- Admin add/remove/list commands
- Whitelist and permission management
- VPS suspension records and audit logs
- Port allocation and port management
- Broadcast and maintenance-style administrative controls

### Monitoring and Web SSH
- Host uptime, system status, dashboards, charts, and resource views
- Browser-based Web SSH terminal
- Configurable Web SSH port, session lifetime, session limits, and random PIN protection

### Safety and operations
- Configurable command timeouts and rate limits
- Container audit and database backup commands
- Role-based VPS access controls

> Feature availability depends on host setup and `.env` settings. The installer now installs LXD on a fresh Ubuntu/Debian host and initializes it with automatic defaults. If LXD is already responding, its existing storage pools, networks and configuration are left untouched. Review firewall rules and Web SSH exposure before production use.

## One-line installation

On Ubuntu/Debian, run as root:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/snbla607-dot/vpsbot/customized/billi-v-advanced/install.sh)
```

The installer downloads the application and starts an interactive setup wizard. You enter the Discord token, main admin ID, optional VPS role ID, VPS public IP/hostname, command prefix, storage pool, Web SSH settings, and extra owner IDs during installation. The token is hidden while typing.

The installer downloads the customized branch, installs system packages, checks for an existing LXD daemon, installs LXD from the Snap stable channel when needed, and runs `lxd init --auto` only after a fresh LXD install. Existing LXD configuration is not reinitialized. It installs all Python runtime dependencies (including Matplotlib for PNG charts), securely prompts for an optional AI API key and public WebSSH URL, writes `/opt/sanity/.env` with permissions `600`, and creates/enables the `sanity` systemd service.

## What you need before installing

1. A Discord application and bot token from the Discord Developer Portal.
2. Your Discord user ID for the main admin.
3. Your VPS public IP or public hostname.
4. A supported Ubuntu/Debian host with internet access. The installer can set up LXD automatically; existing working LXD configurations are preserved.

To copy Discord IDs, enable Developer Mode in Discord and use Copy ID. You can leave the VPS role ID blank if you want Sanity to manage/create its role.

## Service management

```bash
systemctl status sanity
systemctl restart sanity
systemctl stop sanity
journalctl -u sanity -f
```

Configuration is stored at `/opt/sanity/.env`. To change settings later:

```bash
nano /opt/sanity/.env
systemctl restart sanity
```

## Repository files

- `bot.py` — Discord bot application
- `webssh.html` — Web SSH frontend
- `.env.example` — safe configuration template; no live secrets
- `install.sh` — interactive one-line installer
- `README.md` — documentation

## Security

- Never commit `.env`, real Discord tokens, private keys, or passwords to a public repository.
- If a token was ever exposed publicly, revoke it in the Discord Developer Portal and generate a replacement.
- Keep `/opt/sanity/.env` private (`600`).
- Keep Web SSH behind appropriate firewall rules or a trusted reverse proxy.


## Billi.v advanced customization

The customized branch adds the following commands:

- `!webssh-link` — show the public WebSSH landing page.
- `!webssh-link set https://ssh.example.com` — set the public landing URL (admin only; saved in the bot settings database).
- `!sshx [vps_number]` — start the SSHX CLI inside one of your own running VPS containers and return its session URL when available. SSHX must already be installed inside that VPS.
- `!ai-fix <error>` — request a cautious diagnosis from an OpenAI-compatible API. The bot scrubs known secret patterns and never executes AI suggestions.
- `!status-image` — send a PNG chart of live host CPU, RAM and disk utilization (admin only).
- `!lxd-status` — inspect local LXD daemon version, container counts, storage pools and networks (admin only).

### 20 additional operations features

**Host diagnostics (admin only)**
- `!host-disk` — filesystem and mount usage.
- `!host-memory` — RAM and swap details.
- `!host-cpu` — load, logical CPU count and processor information.
- `!host-network` — host interfaces and routes.
- `!host-firewall` — read-only UFW/nftables/iptables inspection.
- `!host-security` — security-service and kernel network-setting overview.

**LXD inventory (admin only)**
- `!lxd-images` — cached images.
- `!lxd-profiles` — profiles.
- `!lxd-storage` — storage pools.
- `!lxd-networks` — networks.
- `!lxd-operations` — tracked operations.
- `!lxd-projects` — projects.
- `!lxd-snapshots <container>` — snapshots for a container registered in the bot database.

**Your VPS diagnostics (owner only)**
Use the VPS number shown by `!myvps`:
- `!vps-health <number>` — uptime, memory and filesystem overview.
- `!vps-disk <number>` — filesystem and inode usage.
- `!vps-memory <number>` — RAM and swap.
- `!vps-cpu <number>` — CPU count and load.
- `!vps-services <number>` — failed services (systemd/OpenRC).
- `!vps-updates <number>` — read-only package update preview; does not install updates.
- `!vps-firewall <number>` — read-only guest firewall inspection.

All 20 additions are diagnostics only. Host/LXD commands require bot-admin access; guest diagnostics resolve the caller's own VPS list and do not accept arbitrary shell commands. Output is secret-scrubbed before being sent to Discord.

### Optional environment settings

Copy these into `.env` and configure them:

```env
BOT_DEVELOPER=Customized by @billi.v
WEBSSH_PUBLIC_URL=https://ssh.example.com
AI_API_KEY=
AI_API_URL=https://api.openai.com/v1/chat/completions
AI_MODEL=gpt-4o-mini
```

Matplotlib is installed automatically by the updated installer and is used by `!status-image`.

**Security notes:** WebSSH public URLs are landing-page links, not bearer session tokens. SSHX URLs grant terminal access to whoever possesses the link; share them privately and stop sessions after use. AI diagnostics send the supplied, secret-redacted error text to the configured API provider. AI-generated fixes are advisory and are never run automatically.
