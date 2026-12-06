# Glossary

**Ansible** — the automation tool. You describe the
state you want, in YAML, and Ansible makes the fleet
match it.

**Control node** — the machine Ansible runs on. Here,
your laptop.

**Managed node** — a machine Ansible manages. Here,
the four containers: web01, web02, db01, mon01.

**Inventory** — the list of managed nodes and their
groups, in `inventory/hosts.yml`.

**Group** — a named set of nodes, like `web` or `db`.
Plays target groups; variables can be set per group.

**Group_vars** — variables set for a whole group, in
`inventory/group_vars/`. Files in `group_vars/all/`
apply to every node.

**Playbook** — a YAML file with a list of plays. The
thing you run.

**Play** — one entry in a playbook: it names its hosts
and the tasks to run on them.

**Task** — one module call inside a play: install this
package, write this file, start this service.

**Module** — the unit of work a task calls, like
`template`, `copy`, `apt`, or `service`. Modules know
how to compare the current state with the wanted state.

**Handler** — a task that only runs when another task
notifies it. The classic use is restarting a service
after its config changes.

**Role** — a reusable bundle of tasks, handlers, and
templates for one kind of machine, in `roles/<name>/`.

**Template** — a file with Jinja2 expressions that
Ansible renders per host, usually with the `template`
module. The `{{ }}` braces are filled in from variables.

**Jinja2** — the templating language Ansible uses.
`{{ app_env }}` is a variable; `{% if %}` is a
conditional; `{{ app_envs[app_env].db_host }}` is a
lookup into a dictionary.

**Idempotency** — the property that running a playbook
twice changes nothing the second time. The second run
is the test.

**Check mode** — running a playbook with `--check`:
Ansible reports what it *would* change, without
changing anything. Add `--diff` to see the differences.

**Drift** — the state of a node that no longer matches
the playbook, usually because someone edited a file by
hand on the node.

**Vault** — Ansible Vault: encrypted files (and
variables) that hold secrets, decrypted only when a
playbook runs with a vault password.

**Recap** — the `PLAY RECAP` block at the end of a run:
per host, how many tasks were ok, changed, unreachable,
failed, or skipped.

**Stand-in fleet** — the local test fleet the verify
scripts use: each host mapped to localhost with its
own temp root, so playbooks run for real without Docker
and without a live fleet.

**Extra vars** — variables passed on the command line
with `-e`, like `-e app_env=prod`. They override
everything else.

Next: [Contributing](Contributing)
