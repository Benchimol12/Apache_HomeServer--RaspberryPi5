# Pi5 HomeServer

![CI](https://github.com/<your-username>/pi5-homeserver/actions/workflows/ci.yml/badge.svg)
![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%205-c51a4a)
![OS](https://img.shields.io/badge/OS-Raspberry%20Pi%20OS-2ea44f)
![Status](https://img.shields.io/badge/status-work%20in%20progress-orange)

> A self-hosted home server running on a Raspberry Pi 5: web hosting, network-wide ad blocking, database administration, restricted remote access and, as a next step, IoT device control. Built, documented and hardened step by step.

---

## Table of contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Feature status](#feature-status)
4. [Hardware and software](#hardware-and-software)
5. [Implemented features and evidence](#implemented-features-and-evidence)
6. [Repository structure](#repository-structure)
7. [Quick start](#quick-start)
8. [Security notes](#security-notes)
9. [Roadmap](#roadmap)
10. [Lessons learned](#lessons-learned)
11. [Workflow and contributing](#workflow-and-contributing)
12. [Disclaimer](#disclaimer)
13. [License](#license)

---

## Overview

**Goal:** turn a Raspberry Pi 5 into a small, secure and reproducible home server that can grow over time.

**Why this project:** hands-on practice with Linux administration, network services, web hosting, DNS filtering, database management and security hardening, which are skills shared by cybersecurity and computer/electrical engineering work.

**Current scope**

- Remote administration over SSH, restricted to the local network
- Network-wide ad and tracker blocking with Pi-hole
- Apache web server hosting three test websites
- MariaDB database with phpMyAdmin, served through Apache

**Planned scope:** IoT device control through web pages (Apache + backend API + MQTT), VPN for secure remote access, monitoring, automated backups. See the [Roadmap](#roadmap).

> The project is intentionally open-ended. The structure below is modular so that new components can be added without reorganising what already exists.

---

## Architecture

```mermaid
flowchart LR
    Admin["Admin PC"] -->|"SSH (LAN only)"| Pi
    Clients["LAN clients"] -->|"DNS queries"| Pi
    Clients -->|"HTTP/HTTPS"| Pi

    subgraph Pi["Raspberry Pi 5 - Raspberry Pi OS"]
        SSHD["OpenSSH server"]
        PiHole["Pi-hole (DNS filtering)"]
        Apache["Apache2"]
        Sites["3 test websites"]
        PMA["phpMyAdmin"]
        DB[("MariaDB")]
        IoT["IoT backend / MQTT (planned)"]

        Apache --> Sites
        Apache --> PMA
        PMA --> DB
        Apache -.-> IoT
    end

    Internet(("Internet")) -. "no inbound exposure" .-> Pi
```

More detail, including design decisions, in [`docs/architecture.md`](docs/architecture.md).

> 📷 **Evidence placeholder:** add a network diagram or screenshot of your real topology as `docs/evidence/architecture-network-diagram.png`.

---

## Feature status

| Component | Status | Details | Evidence |
|---|---|---|---|
| SSH restricted to the local network | ✅ Implemented | [`ssh/`](ssh/) | `docs/evidence/ssh-*` |
| Pi-hole | 🚧 in progress | [`pihole/`](pihole/) | `docs/evidence/pihole-*` |
| Apache web server + 3 test websites | 🚧 in progress | [`apache/`](apache/) | `docs/evidence/apache-*` |
| MariaDB | 🚧 in progress | [`mariadb/`](mariadb/) | `docs/evidence/mariadb-*` |
| phpMyAdmin (via Apache) | 🚧 in progress | [`mariadb/`](mariadb/), [`apache/`](apache/) | `docs/evidence/phpmyadmin-*` |
| SSH key-only authentication + fail2ban | 💡 Planned / to verify | [`ssh/`](ssh/) | n/a |
| Firewall (ufw / nftables) | 💡 Planned / to verify | [`docs/security.md`](docs/security.md) | n/a |
| HTTPS (TLS) on Apache | 💡 Planned | [`apache/`](apache/) | n/a |
| IoT control (backend + MQTT) | 💡 Planned | [`iot/`](iot/) | n/a |
| VPN remote access (WireGuard/Tailscale) | 💡 Planned | [`docs/roadmap.md`](docs/roadmap.md) | n/a |
| Backups and monitoring | 💡 Planned | [`docs/roadmap.md`](docs/roadmap.md) | n/a |

Legend: ✅ implemented · 🚧 in progress · 💡 planned

---

## Hardware and software

| Item | Details |
|---|---|
| Board | Raspberry Pi 5 (8GB LPDDR4X) |
| Storage | 128GB microSD |
| Power supply | official 27W USB-C |
| Cooling | TODO: active cooler / case |
| Operating system | 64-bit Desktop Raspberry Pi OS 
| Kernel version | Linux 6.12.115+rpt-rpi-2712 |
| Debian version | Debian GNU/Linux 12 (bookworm)  |
| Web server | Apache2 (Apache/2.4.71 (Debian)) |
| Database | MariaDB (10.11.19-MariaDB-0+deb12u1 Debian 12) |
| DB admin | phpMyAdmin (4:5.2.1+dfsg-1+deb12u1) |
| Pi-hole system managing scripts |  Core version is v6.3 |
| Pi-hole DNS filtering |  FTL (Faster Than Light) version is v6.4.1 |
| Pi-hole web interface |  Web version is v6.4 |
| Remote access | OpenSSH server (1:9.2p1-2+deb12u10) |

---

## Implemented features and evidence

Each feature has a short description and a reserved spot for evidence (screenshots, command output, configuration excerpts). Replace each placeholder with the real file and remove the `TODO` markers.

> ⚠️ **Before publishing any evidence**, sanitise it: blur or replace public IPs, MAC addresses, tokens, passwords, session cookies and any hostnames you do not want public. See [`docs/evidence/README.md`](docs/evidence/README.md).

### 1. SSH restricted to the local network

**What was done:** SSH access is only possible from inside the same local network and only by the predefined users. The users cannot have root priviliges.
**How it was done:** To restric the access only to the local network no router port forwarding was configured and to restric the users it was necessary to add comands to the sshd_config file located in "/etc/ssh". This configurations were made in order to limit the access from outside (internet) and avoid possible security breaches of having a server exposed online.
**Details:** [`ssh/README.md`](ssh/README.md)

> 📷 **Evidence placeholders**
> - `docs/evidence/ssh-lan-connection-success.png`: successful SSH login from a LAN device
> - `docs/evidence/ssh-external-connection-blocked.png`: failed/blocked attempt from outside the LAN
> - `docs/evidence/ssh-config-excerpt.txt`: relevant configuration (sanitised)

### 2. Pi-hole installation

**What was done:** Pi-hole installed and acting as the network DNS filter.
**How it was done:** TODO: installer used, static IP / DHCP reservation, upstream DNS, router or per-device DNS configuration, how the port conflict with Apache was handled.
**Details:** [`pihole/README.md`](pihole/README.md)

> 📷 **Evidence placeholders**
> - `docs/evidence/pihole-dashboard.png`: dashboard with queries and blocked percentage
> - `docs/evidence/pihole-blocked-domain-test.png`: a known ad domain being blocked from a client
> - `docs/evidence/pihole-client-dns-config.png`: client or router pointing to the Pi

### 3. Apache web server and three test websites

**What was done:** Apache2 installed and serving three independent test websites.
**How it was done:** TODO: virtual hosts or ports/paths used, document roots, how names are resolved on the LAN.
**Details:** [`apache/README.md`](apache/README.md)

> 📷 **Evidence placeholders**
> - `docs/evidence/apache-default-page.png`: Apache running
> - `docs/evidence/apache-site1.png`, `apache-site2.png`, `apache-site3.png`: each test website in a browser
> - `docs/evidence/apache-sites-enabled.txt`: output of `apache2ctl -S` (sanitised)

### 4. MariaDB and phpMyAdmin (served by Apache)

**What was done:** MariaDB installed and secured; phpMyAdmin available through Apache for database administration.
**How it was done:** TODO: secure-installation steps, dedicated database user(s), phpMyAdmin access restriction.
**Details:** [`mariadb/README.md`](mariadb/README.md)

> 📷 **Evidence placeholders**
> - `docs/evidence/mariadb-service-status.png`: `systemctl status mariadb`
> - `docs/evidence/phpmyadmin-login.png`: login page (no credentials visible)
> - `docs/evidence/phpmyadmin-database-view.png`: example test database
> - `docs/evidence/phpmyadmin-access-restriction.png`: proof that access is limited (config or blocked request)

---

## Repository structure

```
pi5-homeserver/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example               # example variables, never real values
├── docs/
│   ├── architecture.md        # diagram and design decisions
│   ├── installation.md        # step-by-step from a clean Raspberry Pi OS
│   ├── security.md            # hardening, exposed ports, threat model
│   ├── roadmap.md             # planned work
│   └── evidence/              # screenshots and sanitised outputs
├── apache/
│   ├── sites-available/       # virtual host examples
│   ├── conf-available/        # security headers, TLS (examples)
│   └── www/                   # website content
├── mariadb/                   # MariaDB and phpMyAdmin notes
├── pihole/                    # Pi-hole configuration notes and adlists
├── ssh/                       # SSH hardening examples and notes
├── iot/                       # planned: backend API, MQTT, firmware
│   ├── backend/
│   ├── mqtt/
│   └── firmware/
├── scripts/
│   └── healthcheck.sh         # checks that core services are running
├── systemd/                   # custom service units (future)
└── .github/
    ├── workflows/ci.yml       # shellcheck + secret scanning
    ├── ISSUE_TEMPLATE/
    └── PULL_REQUEST_TEMPLATE.md
```

Only configuration files, scripts and documentation are versioned. System images, database dumps, logs and secrets are excluded through [`.gitignore`](.gitignore).

---

## Quick start

Full instructions: [`docs/installation.md`](docs/installation.md). Summary:

```bash
# 1. Clone the repository on your admin machine (or on the Pi)
git clone https://github.com/<your-username>/pi5-homeserver.git
cd pi5-homeserver

# 2. Create your local environment file (never commit it)
cp .env.example .env
nano .env

# 3. Follow docs/installation.md to install and configure each component

# 4. Verify that the core services are running
chmod +x scripts/healthcheck.sh
./scripts/healthcheck.sh
```

---

## Security notes

- SSH is restricted to the local network.
- Nothing is intentionally exposed to the internet. Do **not** expose phpMyAdmin or the Pi-hole admin interface publicly; these are frequent attack targets.
- No credentials, keys or tokens are stored in this repository. CI runs secret scanning on every push.
- Hardening measures marked "planned" in [Feature status](#feature-status) are not claimed as done.

Full details and the threat model: [`docs/security.md`](docs/security.md).

---

## Roadmap

Short version (full list in [`docs/roadmap.md`](docs/roadmap.md)):

- [x] SSH restricted to the LAN
- [x] Pi-hole
- [x] Apache with three test websites
- [x] MariaDB and phpMyAdmin
- [ ] SSH key-only authentication and fail2ban
- [ ] Firewall with default-deny policy
- [ ] HTTPS with TLS on Apache
- [ ] IoT backend (API) and MQTT broker
- [ ] First IoT device controlled from a web page
- [ ] WireGuard or Tailscale for secure remote access
- [ ] Automated backups and monitoring
- [ ] Setup automation (`setup.sh` or Ansible)

---

## Lessons learned

Use this section to record real problems and how you solved them. It is one of the most valuable parts of a practical project.

| Problem | Cause | Solution |
|---|---|---|
| TODO: e.g. port 80 conflict between Pi-hole and Apache | TODO | TODO |
| TODO | TODO | TODO |

---

## Workflow and contributing

- `main` is always stable. New work goes in branches such as `feature/mqtt` or `fix/apache-vhost`, merged through Pull Requests.
- Commit messages are short and descriptive, for example `feat(apache): add security headers`.
- Ideas and tasks are tracked as GitHub Issues; milestones are tagged as releases (`v0.1.0`, `v0.2.0`, ...).

Suggestions and issues are welcome through the issue templates.

---

## Disclaimer

This is a personal learning and portfolio project, provided as-is. Configurations are meant for a private home network. Review and adapt everything before using it in another environment.

---

## License

Released under the [MIT License](LICENSE).
