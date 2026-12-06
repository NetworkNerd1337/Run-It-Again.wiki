# Lab 02 — Idempotency

Run the same playbook twice. Learn what idempotency is,
why `shell` breaks it, and why a raw template in a
browser is the same bug wearing a different hat.

## The concept

A good playbook is **idempotent**: run it once, it makes
the change; run it again, it reports nothing changed.
The second run is the test — if the recap still says
`changed=1`, the playbook is not describing a state, it
is repeating an action.

Ansible's modules are built for this. The `template`
module compares the rendered file with the file on disk
and only writes when they differ. The `shell` module
cannot compare anything — it just runs a command, and
Ansible has to report `changed` because it cannot prove
nothing happened.

## What breaks

The status page is deployed with `shell: cp` instead of
the `template` module. Two things go wrong at once:

- The second run still reports `changed=1`. The
  playbook never settles.
- The page lands unrendered. The file on the node still
  contains `{{ app_env }}` and `{{ app_name }}` — the
  template was copied, never rendered. Open the page
  and you see the braces.

## The fix

Put the `template` task back. Run the playbook twice:
the first run changes the file, the second reports
`changed=0`, and the page shows the app's name and
environment.

## Prove it

```bash
python labs/02-idempotency/verify.py
```

It runs the playbook twice against a stand-in fleet and
checks the second run changes nothing and the rendered
page carries no template braces.

Next: [Lab 03 — Variables and templating](Lab-03-Variables-And-Templating)
