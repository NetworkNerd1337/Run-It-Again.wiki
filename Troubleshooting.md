# Troubleshooting

What to do when the fleet does not behave.

## `ansible: command not found`

Ansible is not installed in the shell you are using.
Activate the virtual environment (`source .venv/bin/activate`)
or use the venv's binaries directly
(`.venv/bin/ansible all -m ping`). The install step is
`.venv/bin/pip install -r requirements.txt` from the
repo root.

## `UNREACHABLE` on every host

The fleet is not up, or SSH is not answering yet. Check
`docker compose ps` — all four containers should be
running — then poll the SSH port (see [Home](Home) for
the loop). If a container keeps restarting, check its
logs with `docker compose logs <name>`.

## `Permission denied (publickey,password)`

The SSH key is not on the node, or the password is
wrong. The demo password is `ansible-demo` (demo value
only). To copy a key: `ssh-copy-id -p 2221 -i ~/.ssh/fleet
ansible@127.0.0.1`, and repeat for ports 2224, 2222,
and 2223.

## `Attempting to decrypt but no vault secrets found`

A playbook needs the vault and you did not give it a
vault password. Run with `--ask-vault-pass` and enter
`fleet-demo` (demo value only), or pass
`--vault-password-file` with a file holding it.

## The playbook runs green but nothing changed

Read the recap, not the exit code. `ok` with
`changed=0` means the playbook decided there was
nothing to do — which is right on a second run, and a
symptom on a first run. Check for a `when` guard that
skips the task (Lab 04), or a task that reports `ok`
without doing the work.

## The second run still reports `changed=1`

The playbook is not idempotent. The usual cause is a
`shell` task (Lab 02, Lab 05): `shell` cannot compare,
so it reports changed every time. Replace it with the
module that owns the job — `template` for a file,
`copy` for content, `apt` for a package.

## Check mode says `changed=0` but the file is wrong

Check mode can only see what the playbook's modules
can compare. A `shell` task is skipped in check mode,
so drift it writes is invisible (Lab 05). If check
mode is blind, the task is the problem, not check mode.

## The page shows `{{ app_env }}`

The template was copied, never rendered — a `shell: cp`
where a `template` task belongs (Lab 02). Put the
`template` task back and run the playbook again.

## A verify script fails after a break

That is the point — the break is supposed to make it
fail. Read which check failed: it names the symptom.
If the verify fails on a clean repo, run
`python labs/reset-all.py` first, then the verify again.

## I broke something I cannot fix

Run the lab's `fix_it.py`, or `python labs/reset-all.py`
to restore all the playbooks. `docker compose down`
wipes the fleet and starts fresh.

Next: [FAQ](FAQ)
