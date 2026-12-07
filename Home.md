# Run It Again

Ansible config management, learned by breaking a small
server fleet on purpose and fixing it. One fleet, eight
labs, one real thing broken and fixed in each.

The reference environment is **the fleet**: four small
servers (two web nodes, a database node, and a monitor
node) running a demo web app, implemented as containers
on your laptop and managed over SSH. Ansible runs on
your laptop as the control node. Pure YAML, with a little
Python where the labs need it.

**Every credential in this repo is a demo value.** The
SSH password (`ansible-demo`), the vault password
(`fleet-demo`), and the database password are throwaway
values for a lab on a laptop. They protect nothing real.

## Quick start

```bash
git clone https://github.com/NetworkNerd1337/Run-It-Again.git
cd Run-It-Again
docker compose up -d
```

Wait for the fleet (poll, do not guess. SSH is up when
the port answers):

```bash
for _ in $(seq 1 30); do
  if (echo > /dev/tcp/127.0.0.1/2221) 2>/dev/null; then
    echo "fleet is up"
    break
  fi
  sleep 2
done
```

Then prove Ansible can reach every node:

```bash
ansible all -m ping
```

You should see a green `SUCCESS` for `web01`, `web02`,
`db01`, and `mon01`.

[Lab 00: Setup](Lab-00-Setup) walks through all of this
in detail.

## The labs

| Lab | Title | What breaks |
| --- | --- | --- |
| 00 | [Setup](Lab-00-Setup) | Nothing (get the fleet running) |
| 01 | [First playbook](Lab-01-First-Playbook) | The playbook runs on every host, including the ones it should never touch |
| 02 | [Idempotency](Lab-02-Idempotency) | The playbook changes things on every run, and the page lands unrendered |
| 03 | [Variables and templating](Lab-03-Variables-And-Templating) | The config leaks production values into dev |
| 04 | [Roles](Lab-04-Roles) | The web role configures one host and silently skips the other |
| 05 | [Drift](Lab-05-Drift) | A hand edit on a node, and check mode cannot see it |
| 06 | [Secrets and vault](Lab-06-Secrets-And-Vault) | The database password sits in plain text in the repo |
| Capstone | [The rebuild](Capstone-The-Rebuild) | All five bugs at once, on a fleet rebuilt from the playbooks alone |

## How a lab works

1. **Break it**: run the lab's `break_it.py`.
2. **See it fail**: run the playbook, with the exact
   commands in the lab README.
3. **Fix it**: edit the playbook, following the fix-it
   steps.
4. **Prove it**: run the lab's `verify.py`. All checks
   green means the lab is done, and every verify proves
   two things: the fault is gone, and the fleet still
   works. The verify scripts run Ansible against a local
   stand-in fleet, so they work without Docker and
   without a live fleet.

Stuck? A lab's `fix_it.py` applies the fix for you. To undo
every lab's break at once: `python labs/reset-all.py`.

## Answers

**Spoiler warning.** Every lab folder has a `fix_it.py` that applies the finished fix for that lab, and `capstone/fix_it.py` fixes every fault in the capstone. They live on the `main` branch, not a separate one, and the repo's CI runs them.

Opening one gives away that lab's answer, and running one skips the exercise. `break_it.py` only sets up the fault, so it is safe to run. Each lab's README walks through its own steps, so reading ahead in a lab can give those away too.

Try each lab on your own first. Using these when you are truly stuck is fine.

## The series

This is one of six labs in the Application Platform Series. Same formula every time: one thing, built up lab by lab, on your laptop, for $0. Pick any of them, start at Lab 00, and go in order inside that repo. You don't need to have done the others first.

- [404 Not Found](https://github.com/NetworkNerd1337/404-Not-Found): APIs and backends with FastAPI (versioning, pagination, rate limits)
- [Lost in Transit](https://github.com/NetworkNerd1337/Lost-in-Transit): message queues with RabbitMQ (dead letters, retries, durability)
- [Cache Money](https://github.com/NetworkNerd1337/Cache-Money): caching with Redis (TTLs, stampedes, stale reads)
- [Trust No One](https://github.com/NetworkNerd1337/Trust-No-One): identity, auth and secrets with Keycloak and Vault
- [Hack Yourself](https://github.com/NetworkNerd1337/Hack-Yourself): web app security, attacking and then patching a vulnerable shop
- **Run It Again** (this repo): configuration management with Ansible (idempotency, drift, roles)

More series live on the [Learning Labs](https://ryanthomashuff.com/learning-labs/) page.

Next: [Lab 00: Setup](Lab-00-Setup)
