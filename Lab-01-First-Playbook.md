# Lab 01 — First playbook

Write a playbook that installs and configures the web
server on the fleet. Learn YAML, tasks, and handlers —
and learn what `hosts:` really means.

## The concept

A playbook is a list of plays. Each play names its
hosts, then a list of tasks to run on them. A task is
one module call: install this package, write this file,
start this service. A handler is a task that only runs
when another task notifies it — the classic use is
restarting a service after its config changes.

`playbooks/web.yml` installs nginx, writes the site
config, and starts the service — on the `web` group
only.

## What breaks

The playbook's play says `hosts: all`. It runs on every
host — including the database node and the monitor node,
which get nginx installed and a site config they never
asked for. The playbook runs green everywhere, because
nothing in it fails. It is wrong in a way the recap
cannot show you: the only way to see it is to look at
what each host actually got.

`hosts:` is a target, not a label. `all` means all.

## The fix

Change the play to `hosts: web`. Run it again and check:
the web nodes get nginx, the db and monitor nodes get
nothing.

## Prove it

```bash
python labs/01-first-playbook/verify.py
```

It runs the playbook against a stand-in fleet and checks
that both web nodes got the site config and the db and
monitor nodes did not.

Next: [Lab 02 — Idempotency](Lab-02-Idempotency)
