# Capstone — The rebuild

The fleet is gone. A node died — or the whole fleet got
wiped — and the only thing left is this repo: the
inventory, the playbooks, the roles, the vault. Rebuild
everything from the playbooks alone, and prove the fleet
is identical and the app works.

Except the playbooks have regressed. Five bugs are
planted in them, one from each of Labs 02–06, and the
rebuild will not come out right until all five are found
and fixed. That is the real job: not running the
playbook, but reading the fleet it produces and trusting
nothing until the checks prove it.

## The five bugs

You know all five — each one is a lab you already did.
Find them the way each lab taught you:

1. **Idempotency.** The status page is deployed with
   `shell: cp`. The second run still reports changes,
   and the page lands unrendered.
2. **Variables.** The config template hardcodes
   production values. A dev render points at the
   production database.
3. **Roles.** The web role's config task only runs on
   `web01`. The second web node gets nothing.
4. **Drift.** The config task writes with `shell: echo`.
   Check mode cannot see drift, and the file is wrong
   on every run.
5. **Secrets.** The secrets playbook writes a hardcoded
   password. The vault exists and is ignored.

## Break it

```bash
python capstone/break_it.py
```

All five at once — the fleet as you would find it
after a bad week of quick fixes.

## Fix it

Fix each bug in the file where it lives — or run
`python capstone/fix_it.py` — then rebuild from scratch
and check every symptom again. The fleet is done when
the rebuild is green, the renders are right, both web
nodes match, check mode sees drift, and the deployed
secret is the vault secret.

## Prove it

```bash
python capstone/verify.py
```

Nine checks: syntax, idempotency, both renders, both
web nodes, drift detection and repair, the vault secret,
and the repo grep. All green means the fleet is rebuilt
and identical.

Next: [The fleet](The-Fleet)
