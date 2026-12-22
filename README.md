# Hardened Homelab as Code

This repository packages a self-hosted Ubuntu Docker homelab as sanitized, version-controlled Infrastructure as Code with defense-in-depth defaults spanning the host OS, container runtime, network boundary, and CI/CD pipeline. Every stack, playbook, and workflow is designed for public portfolio review with zero hardcoded secrets, private IPs, or personal identifiers—making it safe to share and reproducible to deploy.

> **Sanitization Notice:** All sensitive values are replaced with environment variables or placeholders (such as `${MEDIA_PATH}`, `192.0.2.10`, and `atlas.<tailnet>.ts.net`). Never commit populated `.env`, `inventory.ini`, or live `config.json` files.

## Architecture & Security Flow

```mermaid
flowchart LR
    EXT["External / Remote Access\n(Tailscale Funnel)"]
    LAN["Trusted LAN\n(192.168.1.0/24)"]

    subgraph HOST["Ubuntu Host (Unattended Upgrades + Disabled DNSStubListener)"]
        FW["UFW Firewall\n(Default-Deny Incoming)"]
        SSH["OpenSSH\n(Key-Only, No Root)"]
        DOCKER["Hardened Docker Engine\n(live-restore, no-new-privileges, log rotation)"]

        subgraph NET_FRONT["Loopback / Interface-Bound Ports"]
            MC["MeshCentral\n(:4430 -> :443)"]
            PH["Pi-hole\n(:53 DNS, :8080 UI)"]
            JF["Jellyfin\n(:8096, media :ro)"]
        end

        subgraph NET_INT["Internal Bridge (internal: true)"]
            DB["MongoDB\n(No External Access)"]
        end
    end

    EXT -->|"HTTPS / Zero-Trust Tunnel"| FW
    LAN -->|"Scoped Local Ports"| FW
    FW -->|"Port 22 (tailscale0 / LAN)"| SSH
    FW -->|"Allowed Service Ports"| DOCKER
    DOCKER --> MC
    DOCKER --> PH
    DOCKER --> JF
    MC -->|"meshcentral-db-net"| DB
```

## Security Controls

| Layer | Control | Implementation |
| --- | --- | --- |
| **Host Hardening** | Firewall & Default-Deny | `hardening/harden-ubuntu.yml` enables UFW (`incoming: deny`, `outgoing: allow`) with rate-limited LAN SSH and Tailscale-scoped service rules |
| **Host Hardening** | SSH Key-Only Enforcement | `/etc/ssh/sshd_config.d/00-hardening.conf` overrides cloud-init (`PermitRootLogin no`, `PasswordAuthentication no`, `AuthenticationMethods publickey`, `MaxAuthTries 3`) with an `authorized_keys` lockout guard and `sshd -t` check |
| **Host Hardening** | Automated Patching | `unattended-upgrades` configured via `20auto-upgrades` and `52unattended-upgrades-local` for Ubuntu security origins and unused kernel/package cleanup |
| **Host Hardening** | DNS Port Hygiene | Disables `systemd-resolved` `DNSStubListener` via drop-in config and links `/etc/resolv.conf` to `/run/systemd/resolve/resolv.conf` so Pi-hole binds port 53 cleanly |
| **Container Security** | Least Privilege | `security_opt: [no-new-privileges:true]` and `cap_drop: [ALL]` with minimal `cap_add` per service; `NET_ADMIN` omitted on Pi-hole unless DHCP is needed |
| **Container Security** | Read-Only Mounts | Jellyfin mounts `${MEDIA_PATH}:/media:ro`; Pi-hole mounts `${DNSMASQ_CONFIG_PATH}:/etc/dnsmasq.d:ro` |
| **Container Security** | Daemon Hardening & Hygiene | `/etc/docker/daemon.json` sets `live-restore: true`, `no-new-privileges: true`, `userland-proxy: false`, and `json-file` log rotation (`10m` × `3`); Compose stacks enforce `pids_limit`, `healthcheck`, `restart: unless-stopped`, and fail-closed `${VAR:?}` secrets |
| **Network / Zero-Trust** | Explicit Interface Binding | All Compose ports default to `127.0.0.1` via `${HOST_BIND_IP}` / `${PIHOLE_BIND_IP}` to prevent accidental `0.0.0.0` exposure bypassing UFW |
| **Network / Zero-Trust** | Network Segmentation | MeshCentral separates its frontend network from an `internal: true` database network (`meshcentral-db-net`), isolating MongoDB from external traffic |
| **Network / Zero-Trust** | Remote Access Boundary | External access routes through Tailscale / Tailscale Funnel (`atlas.<tailnet>.ts.net`) rather than exposing raw host ports to the public internet |
| **CI/CD Scanning** | Automated IaC & Secret Gates | `.github/workflows/security-scan.yml` runs `aquasecurity/trivy-action@v0.36.0` on every push and PR to `main` in parallel `config` and `fs` (`secret`) modes, failing on `HIGH` or `CRITICAL` findings |

## Automated Encrypted Backups & Disaster Recovery

To ensure rapid recovery without backing up regenerable OS or container image layers, `atlas` runs automated nightly backups to a local NAS target using **Restic** over **SFTP**, orchestrated by `systemd`:

* **Least-Privilege Transport:** Connects to the NAS via a dedicated, SFTP-only backup account restricted to the backup directory using passwordless `ed25519` SSH key authentication.
* **Pre-Backup Database & State Hooks:** Before snapshotting, `/usr/local/sbin/atlas-backup.sh` creates a clean live `mongodump` archive of MeshCentral's MongoDB, exports custom Wazuh rules (`local_rules.xml`) and Discord integration scripts, and generates rebuild manifests (`apt-mark showmanual` and container inventory).
* **Encrypted, Deduplicated Snapshots:** Backs up Docker Compose stacks, host hardening configs (`/etc/ufw`, `/etc/ssh`, `/etc/fail2ban`, `/var/ossec/etc/ossec.conf`, `/etc/systemd/system`), and staging dumps while excluding high-churn caches, transcodes, logs, and raw live database files.
* **Retention, Verification & Alerting:** Scheduled nightly at 03:00 via `atlas-backup.timer` (`Persistent=true`), applying a `7 daily / 4 weekly / 6 monthly` prune policy, running automated `restic check --read-data-subset=5%` integrity verification, and posting color-coded success/failure embeds to a dedicated Discord webhook.
* **Restore-Tested:** Verified end-to-end by decrypting and restoring `/var/ossec/etc/ossec.conf` from the NAS snapshot while preserving original file ownership and permissions.

## Services & Monitoring

| Service | Deployment | Purpose & Security Controls |
| :--- | :--- | :--- |
| **Wazuh SIEM** | Single-node Docker Compose + Host Agent | Centralized log monitoring, File Integrity Monitoring (FIM) with `<ignore>` noise tuning for high-churn database directories, and custom Python webhook alerting (`custom-discord`) to Discord for Level 7+ alerts. |

### Wazuh SIEM Alerting & FIM Tuning (Sanitized)

```xml
<!-- Manager: config/wazuh_cluster/wazuh_manager.conf (inside first <ossec_config>) -->
<integration>
  <name>custom-discord</name>
  <hook_url>[https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN](https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN)</hook_url>
  <level>7</level>
  <alert_format>json</alert_format>
</integration>
```

```xml
<!-- Host Agent: /var/ossec/etc/ossec.conf (inside <syscheck>) -->
<!-- Suppress recurring FIM false positives from high-churn container database files -->
<ignore>/path/to/docker/meshcentral/mongodb_data</ignore>
```

## Repository Structure

```text
.
├── docker/
│   ├── jellyfin/      # Hardened media server stack (.env.example + docker-compose.yml)
│   ├── pihole/        # Hardened DNS sinkhole stack (.env.example + docker-compose.yml)
│   └── meshcentral/   # Remote management stack (config.example.json + .env.example + docker-compose.yml)
├── hardening/
│   ├── harden-ubuntu.yml      # Idempotent Ansible host-hardening playbook
│   └── inventory.example.ini  # Sanitized inventory template
├── .github/workflows/
│   └── security-scan.yml      # Trivy config + secret scanning workflow
└── docs/                      # Space for future architecture notes and runbooks
```

## How to Deploy

### 1. Harden the Ubuntu Host with Ansible

Ensure your SSH public key is already installed in `~/.ssh/authorized_keys` on the target host, and that the `community.general` Ansible collection is available (`ansible-galaxy collection install community.general`).

```bash
cd hardening
cp inventory.example.ini inventory.ini
# Edit inventory.ini with your host IP or Tailscale MagicDNS name and SSH user

# Dry-run first to inspect planned changes
ansible-playbook -i inventory.ini harden-ubuntu.yml --check --diff

# Apply hardening
ansible-playbook -i inventory.ini harden-ubuntu.yml
```

### 2. Configure Environment Files

Copy each stack's `.env.example` to `.env` and populate real values locally (never commit `.env` files):

```bash
cp docker/jellyfin/.env.example docker/jellyfin/.env
cp docker/pihole/.env.example docker/pihole/.env
cp docker/meshcentral/.env.example docker/meshcentral/.env
```

For MeshCentral, also create and restrict its configuration file:

```bash
mkdir -p docker/meshcentral/data
cp docker/meshcentral/config.example.json docker/meshcentral/data/config.json
chmod 600 docker/meshcentral/data/config.json
# Replace <CHANGE_ME_*>, <LAN_IP>, <TAILSCALE_IP>, and atlas.<tailnet>.ts.net
```

Generate strong secrets locally with `openssl rand -base64 24` (for example, `PIHOLE_WEB_PASSWORD`).

### 3. Validate and Launch the Docker Compose Stacks

Run each stack independently:

```bash
for stack in jellyfin pihole meshcentral; do
  (
    cd "docker/${stack}"
    docker compose config --quiet
    docker compose up -d
  )
done
```

Verify running services and healthchecks with `docker ps`.

## Lessons Learned & Future Improvements

- **Ubuntu OpenSSH drop-in precedence matters:** Naming the SSH drop-in `00-hardening.conf` instead of `99-hardening.conf` ensures key-only rules win over cloud-init's `50-cloud-init.conf` under OpenSSH's first-match-wins behavior.
- **Docker can bypass UFW:** Publishing ports on `0.0.0.0` writes `iptables` rules ahead of UFW's `INPUT` chain; explicitly binding to `127.0.0.1` or a trusted interface IP prevents unintended exposure.
- **Freeing port 53 cleanly requires updating `resolv.conf`:** Disabling `DNSStubListener` without repointing `/etc/resolv.conf` to `/run/systemd/resolve/resolv.conf` breaks host DNS resolution.
- **Planned improvements:**
  - Pin container images to immutable digests and GitHub Actions to full commit SHAs, managed with Renovate/Dependabot.
  - Enable MongoDB authentication by default on fresh MeshCentral deployments and evaluate Docker secrets / SOPS + age for encrypted secret management.
  - Add a reverse proxy (Caddy/Traefik) with TLS automation, automated off-host encrypted backups, and `ansible-lint` / `yamllint` / `actionlint` checks in CI.
  - Populate `docs/` with threat-model notes, backup/restore runbooks, and Tailscale ACL examples.
