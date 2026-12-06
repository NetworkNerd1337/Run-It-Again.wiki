# Lab 03 — Variables and templating

One playbook, three environments. Learn variables,
group_vars, and Jinja2 templates — and learn how a
hardcoded value in a template leaks production into
dev.

## The concept

Variables let one playbook serve many environments.
`inventory/group_vars/all/main.yml` defines the
environments (`app_envs`: dev, staging, prod) and the
current one (`app_env`, default `dev`). A Jinja2
template reads them:

```
ENV={{ app_env }}
DB_HOST={{ app_envs[app_env].db_host }}
```

Run with `-e app_env=prod` and the same playbook
renders the production config. The environment is data,
not a different playbook.

Group_vars load in a defined order: `group_vars/all/`
files load alphabetically, and a group file like
`group_vars/web.yml` overrides `all`. One gotcha to
remember: if both `group_vars/all.yml` and
`group_vars/all/` exist, Ansible loads only the
directory and silently ignores the file.

## What breaks

The template hardcodes the production values:
`ENV=prod` and `DB_HOST=db-prod.example.test`. The
playbook still runs green, and the file it writes looks
plausible — a dev node pointing at the production
database is the quietest way to ruin a morning.

## The fix

Put the Jinja2 expressions back in the template. Render
for dev and for prod and compare the two files: same
playbook, different values, and neither leaks into the
other.

## Prove it

```bash
python labs/03-variables-templating/verify.py
```

It renders both environments against a stand-in fleet
and checks each file carries only its own values.

Next: [Lab 04 — Roles](Lab-04-Roles)
