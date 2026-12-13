# Hi, I'm David

Telecommunications Engineering student (Network & Telematics track) at the
University of Seville, heading towards infrastructure and cloud engineering
with a strong networking focus. I build and break infrastructure in my home
lab to learn how real systems run and fail, and I document every project:
tests, runbooks and honest limits.

## Featured projects

| Project | What it does |
|---|---|
| [**linux-server-baseline**](https://github.com/davidginer6g/linux-server-baseline)<br>[![CI](https://github.com/davidginer6g/linux-server-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/davidginer6g/linux-server-baseline/actions/workflows/ci.yml) | SSH, UFW and fail2ban hardening that is dry-run by default and refuses to lock you out; verified backups with a restore script; a sandboxed systemd timer. Tested with bats and with systemd running inside Docker. |
| [**linux-host-monitor**](https://github.com/davidginer6g/linux-host-monitor)<br>[![CI](https://github.com/davidginer6g/linux-host-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/davidginer6g/linux-host-monitor/actions/workflows/ci.yml) | Bash monitor that stores CPU, memory and disk usage in PostgreSQL, sends Telegram alerts through a state machine with cooldown and "resolved" messages, and ships a Grafana dashboard and a Docker Compose demo. |
| [**wireguard-netns-lab**](https://github.com/davidginer6g/wireguard-netns-lab)<br>[![CI](https://github.com/davidginer6g/wireguard-netns-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/davidginer6g/wireguard-netns-lab/actions/workflows/ci.yml) | Two network namespaces, a veth "cable" and a WireGuard tunnel. A Python agent classifies the link as ONLINE, DEGRADED or OFFLINE while `tc netem` injects latency, packet loss and outages. |

Every project runs its checks on GitHub Actions (linting, secret scanning
with gitleaks, unit and integration tests) and includes a runbook and a
postmortem template.

## What I work with

- **Linux:** Ubuntu and Debian, systemd (services, timers, sandboxing), SSH, UFW, fail2ban
- **Networking:** TCP/IP, network namespaces, veth pairs, WireGuard, `tc netem`
- **Languages:** Bash, Python, SQL (PostgreSQL, SQLite), Java
- **Containers and CI:** Docker, Docker Compose, GitHub Actions
- **Observability:** Grafana, alerting with state and cooldown
- **Quality and security:** shellcheck, ruff, bats, pytest, gitleaks, least privilege

## Now

- **Next up:** an IT lab for a small company: Windows Server and Active Directory, Microsoft 365 and Entra ID, WireGuard, tested backups and monitoring
- **Learning:** Windows Server · Microsoft 365 / Entra ID · PowerShell · Prometheus
- **Languages:** Spanish (native) · English (B2-C1)

## Contact

- **LinkedIn:** [david-giner-gutiérrez](https://www.linkedin.com/in/david-giner-guti%C3%A9rrez-12710a318)
- **Email:** [dginergutierrez@gmail.com](mailto:dginergutierrez@gmail.com)
