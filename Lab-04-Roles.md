# Lab 04 — Roles

Refactor the mess into roles. Learn what a role is, how
it is laid out, and why a task that only works on one
host is a bug even when it runs green.

## The concept

A playbook that grows past a few tasks turns into a
pile. A **role** is the same work, cut into a shape
with a name and a place for everything:

```
roles/web/
  tasks/main.yml
  handlers/main.yml
  templates/
```

A playbook that uses roles says what the fleet is, not
how to build it: `roles: [web]` on the `web` group.
The role is reusable because it never names a host —
it describes a kind of machine, not a particular one.

Use `inventory_hostname` in templates and file contents
(that is how a file says which host it is for). Never
use it to decide whether a task runs.

## What breaks

The web role's config task has
`when: inventory_hostname == 'web01'`. The role still
runs on every web node — and does nothing on any of
them except the first. The run then fails on the
second web node at the "Enable the fleet site" task,
because the file the symlink points at was never
created. The error is about the link; the cause is
the skipped task above it. Look at the recap: the
second web node shows `skipped=2`, and one of those
skipped tasks is the config deploy. A skipped task is
not a failure — and the failure it causes lands
somewhere else, wearing a different error message.

## The fix

Remove the `when` guard from the web role's config
task. Run the site playbook again: both web nodes get
the config.

## Prove it

```bash
python labs/04-roles/verify.py
```

It runs the site playbook against a stand-in fleet with
two web nodes and checks both got the site config — and
that the db and monitor roles ran too.

Next: [Lab 05 — Drift](Lab-05-Drift)
