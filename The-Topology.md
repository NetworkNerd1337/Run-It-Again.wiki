# The topology

How the fleet is wired together: the inventory, the
groups, the variables, and how the stand-in fleet
mirrors it all.

## The inventory

`inventory/hosts.yml` lists the nodes in groups:

```yaml
all:
  children:
    web:
      hosts:
        web01:
          ansible_host: 127.0.0.1
          ansible_port: 2221
        web02:
          ansible_host: 127.0.0.1
          ansible_port: 2224
    db:
      hosts:
        db01:
          ansible_host: 127.0.0.1
          ansible_port: 2222
    monitor:
      hosts:
        mon01:
          ansible_host: 127.0.0.1
          ansible_port: 2223
```

The control node is your laptop. Ansible connects to
each node over SSH on its mapped port. All ports are
loopback-only — nothing in the fleet is reachable from
outside your laptop.

## Group variables

`inventory/group_vars/` holds the variables, split by
group:

- `all/main.yml` — the environments (`app_envs`: dev,
  staging, prod) and the current one (`app_env`, default
  `dev`).
- `all/vars.yml` — shared values.
- `web.yml`, `db.yml`, `monitor.yml` — per-group values.

The vault lives outside `group_vars`, at
`inventory/vault.yml`, and is loaded only by the
playbook that needs it (`playbooks/secrets.yml`, via
`vars_files`). A vault file inside `group_vars` would be
loaded with every inventory read, so every Ansible
command would need a vault password.

Group_vars load in a defined order: `group_vars/all/`
files load alphabetically, and a group file overrides
`all`. One gotcha: if both `group_vars/all.yml` and
`group_vars/all/` exist, Ansible loads only the
directory and silently ignores the file — so this repo
keeps everything inside the directory.

## The stand-in fleet

The verify scripts and the tests do not need Docker or
a live fleet. `fleet/runner.py` maps each host to
localhost with `ansible_connection=local` and its own
temp root, copies the repo's group_vars into a temp
inventory, and runs the playbook for real — templates
render, recaps report changed counts, check mode shows
diffs. Package installs and service restarts are turned
off in the stand-in (`manage_packages=false`,
`manage_services=false`): those need the real fleet.
Everything else runs exactly as it would live.

The encrypted `vault.yml` is left out of the stand-in
inventory unless a vault password is passed — Ansible
refuses to load an inventory that contains an encrypted
file without one.

## The network

```mermaid
flowchart LR
    classDef charcoal fill:#1A1A1A,stroke:#C9A86A,color:#F5F1E8
    classDef green fill:#1A1A1A,stroke:#4ADE80,color:#4ADE80
    classDef bronze fill:#1A1A1A,stroke:#C9A86A,color:#C9A86A
    classDef blue fill:#1A1A1A,stroke:#38BDF8,color:#38BDF8
    Laptop[Your laptop<br/>Ansible control node]:::green --> W1[web01 :2221]:::blue
    Laptop --> W2[web02 :2224]:::blue
    Laptop --> DB[db01 :2222]:::bronze
    Laptop --> MON[mon01 :2223]:::bronze
    class Laptop,W1,W2,DB,MON charcoal
```

Next: [Troubleshooting](Troubleshooting)
