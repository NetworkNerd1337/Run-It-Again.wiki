# Lab 00 — Setup

Get the fleet running and prove Ansible can reach it.
Nothing here breaks anything — this lab is the ground
the other labs stand on.

## What you build

Four containers on your laptop, each one Ubuntu 24.04
with Python and an SSH server, listening on your laptop
only:

| Node | Group | SSH port |
| --- | --- | --- |
| web01 | web | 2221 |
| web02 | web | 2224 |
| db01 | db | 2222 |
| mon01 | monitor | 2223 |

Ansible runs on your laptop as the control node. The
inventory lives in `inventory/hosts.yml` and groups the
nodes by what they are: two web nodes, a database node,
a monitor node.

## The bootstrap quirk

Ansible needs Python on the target to run its modules —
and a fresh target has no Python yet. The way in is the
`raw` module, which runs a plain shell command over SSH
with no Python on the far end:

```bash
ansible all -m raw -a "which python3 || (apt-get update && apt-get install -y python3)"
```

The fleet's containers ship with Python preinstalled, so
you will not need this step here — but a bare server
will, and this is the move to remember.

## Steps

1. Install Ansible (2.18) in a virtual environment:
   `python3 -m venv .venv` then
   `.venv/bin/pip install -r requirements.txt`.
2. Start the fleet: `docker compose up -d`.
3. Wait for SSH to answer (poll, do not guess — see
   [Home](Home) for the loop).
4. Copy your SSH key to each node, or use the demo
   password `ansible-demo` (demo value only).
5. Run `ansible all -m ping` and watch for four green
   `SUCCESS` lines.

## Prove it

```bash
python labs/00-setup/verify.py
```

It checks the inventory lists four hosts in three
groups, every playbook passes `--syntax-check`, and the
seed data matches the fleet.

Next: [Lab 01 — First playbook](Lab-01-First-Playbook)
