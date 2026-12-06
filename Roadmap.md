# Roadmap

Where Run It Again goes from here. Nothing here is
promised — it is a list of things worth doing, in no
particular order.

## Near term

- **A lab on handlers and rolling restarts.** A config
  change that restarts nginx everywhere at once, and
  the serial rolling restart that keeps the app up
  while it happens.
- **A lab on dynamic inventory.** The static hosts file
  replaced by an inventory script, and what breaks when
  a node appears that the playbook never expected.
- **A lab on templates with loops.** One template that
  renders a different nginx config per node, and the
  loop variable that leaks across hosts.
- **A lab on ansible-lint in CI.** The style rule that
  catches the bug Lab 02 fixes, before the playbook
  ever runs.

## Longer term

- **A lab on roles from Galaxy.** Replace the local web
  role with a community one, and the version pin that
  keeps a Galaxy update from changing the fleet.
- **A lab on check mode in CI.** Run every playbook with
  `--check --diff` on a pull request, and the drift
  report that tells you the fleet moved.
- **A lab on testing roles with Molecule.** The role
  test that catches the Lab 04 bug — a role that works
  on one host and breaks on another — before the role
  ships.
- **A lab on facts and conditionals.** Use a gathered
  fact to decide what a node needs, and the fact that
  is missing on the one node that matters.

## Out of scope

- Production fleet management guides — this is a lab,
  not an operations runbook.
- Real infrastructure — every lab runs on the learner's
  own laptop, against containers they own.
- A second reference fleet — one fleet, well understood,
  beats two fleets half understood.

The full roadmap is in [ROADMAP.md](../../ROADMAP.md) in
the repo.

Next: [Reading order](Reading-Order)
