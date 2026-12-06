# Lab 06 — Secrets and vault

The database password is sitting in plain text. Learn
Ansible Vault: encrypt the secret, keep it out of the
repo, and prove the deployed file still gets the real
value.

## The concept

Every fleet has secrets — database passwords, API keys,
tokens. The wrong place for them is the repo: a password
in a playbook or a variables file is a password in git
history, which is a password forever. The right place is
Ansible Vault: an encrypted file that holds the secret,
decrypted only when the playbook runs.

`inventory/vault.yml` is that file. On disk it is an
AES256 blob; inside, in plaintext, is `db_password`. Run
a playbook that needs it with `--ask-vault-pass` (or
`--vault-password-file`). The playbook reads
`{{ db_password }}`, Ansible decrypts it in memory, and
the value lands only in the deployed file on the node —
mode `0600`.

The vault lives outside `group_vars` on purpose: a vault
file inside `group_vars` would be loaded with every
inventory read, so every Ansible command would need a
vault password. Loaded from the playbook with
`vars_files`, only the playbook that needs the secret
needs the password.

Two rules cover most secret mistakes:

1. A secret appears in exactly one place: the vault. If
   it also appears in a playbook, a variables file, or a
   comment, the vault is decoration.
2. The vault password is not in the repo either. This
   lab's demo password (`fleet-demo`) is written in the
   README because it protects nothing real. A real vault
   password lives in your password manager or a file
   outside the repo, never committed.

## What breaks

The secrets playbook writes a hardcoded password
straight into the deployed file instead of reading the
vault variable. The vault still exists, the playbook
just stopped using it — and the secret sits in the
playbook, in plain text, in the repo, in git history.

## The fix

Put `{{ db_password }}` back in the playbook. Run it
again and check the deployed file holds the vault
value, not the hardcoded one. Then grep the repo for
the hardcoded value: it should appear nowhere.

## Prove it

```bash
python labs/06-secrets-vault/verify.py
```

It decrypts the vault, runs the playbook against a
stand-in fleet, and checks the deployed file holds the
vault secret — and that the hardcoded password appears
nowhere in the repo.

Next: [Capstone — The rebuild](Capstone-The-Rebuild)
