# Lab 05 — Drift

Someone changed a file by hand on a node. Learn how to
spot that with check mode and diff, and how to bring
the node back — and why a playbook written with `shell`
cannot see drift at all.

## The concept

Ansible's promise is that the playbook is the truth
about the fleet. But real places get edited by hand:
someone SSHes in, tweaks a config to fix an incident,
and never writes it down. That is **drift** — the node
no longer matches the playbook.

Check mode finds it. Run a playbook with `--check` and
Ansible reports what it *would* change, without changing
anything. Add `--diff` and it shows the difference,
line by line. If the recap says `changed=1` and the
diff shows your hand-edit, the node drifted. Run the
playbook for real and the file goes back.

That only works when the playbook uses modules that
know how to compare. A `template` task compares the
rendered file with the file on disk, so check mode sees
the difference. A `shell` task cannot compare anything
— in check mode it is skipped entirely, so the recap
says `changed=0` and the drift sits there invisible.

## What breaks

The config task writes with `shell: echo` instead of
the `template` module. Drift the file by hand, run
check mode, and it reports nothing. The drift is right
there in the file and Ansible cannot see it.

## The fix

Put the `template` task back. Run check mode again:
this time it reports the drift and shows the diff. Run
the playbook for real and the file comes back.

## Prove it

```bash
python labs/05-drift/verify.py
```

It deploys the config against a stand-in fleet, drifts
the file by hand, and checks that check mode sees the
drift and a real run repairs it.

Next: [Lab 06 — Secrets and vault](Lab-06-Secrets-And-Vault)
