# The fleet

What the reference environment is, node by node.

## The nodes

| Node | Group | SSH port | Role |
| --- | --- | --- | --- |
| web01 | web | 2221 | Web server |
| web02 | web | 2224 | Web server |
| db01 | db | 2222 | Database and backups |
| mon01 | monitor | 2223 | Monitoring and logs |

Each node is an Ubuntu 24.04 container with Python 3
and an SSH server, listening on your laptop only — every
port is bound to `127.0.0.1`. The containers are defined
in `docker-compose.yml` and built from
`services/Dockerfile`. The SSH user is `ansible` on every
node.

## The app

**FleetStatus** is a small status page served by nginx on
the web nodes, at `http://127.0.0.1:8080/` (web01
publishes port 80 to the laptop). It shows the app name
and the environment it was rendered for. The config it
reads lives at `/etc/fleet/status.conf` on the web
nodes, rendered from `playbooks/templates/status.conf.j2`.

## The credentials

**Every credential in this repo is a demo value.** They
are throwaway values for a lab on a laptop and protect
nothing real.

| Credential | Value | Where it lives |
| --- | --- | --- |
| SSH password | `ansible-demo` | `data/seed.json`, lab READMEs |
| Vault password | `fleet-demo` | `data/seed.json`, lab READMEs |
| Database password | `db-pass-vault-7f3a9c1e` | Encrypted in `inventory/vault.yml` |

The hardcoded password in Lab 06
(`db-pass-plaintext-2b8d4e6f`) is also a demo value — it
exists only so the lab can show what a leaked secret
looks like, and the lab's verify proves it appears
nowhere in the repo once fixed.

## The playbooks

| Playbook | What it does |
| --- | --- |
| `playbooks/web.yml` | Installs and configures nginx on the web group |
| `playbooks/app.yml` | Deploys the app config and status page on the web group |
| `playbooks/site.yml` | Applies the roles to every group |
| `playbooks/secrets.yml` | Deploys the database password from the vault to the db node |

## The roles

| Role | What it does |
| --- | --- |
| `common` | Sudoers and MOTD on every node |
| `web` | Nginx install, site config, service |
| `db` | Backup script and nightly cron entry |
| `monitor` | Fleet check script and logrotate |

Next: [The topology](The-Topology)
