# FAQ

## Do I need Docker?

Yes, for the live fleet: the nodes run in containers.
The verify scripts and the tests do not need it — they
run Ansible against a local stand-in fleet.

## Do I need to know Ansible already?

No. Lab 00 assumes nothing, and each lab explains the
concept in plain language before it breaks anything.
Some YAML and a little command line helps.

## How long does a lab take?

About 30–45 minutes each. The capstone takes a bit
longer — it is five bugs at once.

## Why are there two web nodes?

So Lab 04 can show the failure that only appears with
more than one of a kind: a role that works on `web01`
and silently does nothing on `web02`. One web node
would never catch it.

## What is the stand-in fleet?

The verify scripts map each fleet host to localhost
with its own temp root and run the playbook for real —
templates render, recaps report changed counts, check
mode shows diffs. Package installs and service restarts
are turned off in the stand-in; those need the real
fleet. See [The topology](The-Topology).

## Are the passwords real?

No. Every credential in this repo is a demo value: the
SSH password `ansible-demo`, the vault password
`fleet-demo`, the database password. They protect
nothing real, and Lab 06 is about exactly that
distinction.

## Can I run the labs against a real fleet?

The playbooks are written for the lab fleet — four
containers on your laptop. Pointing them at real
servers would need a real inventory, real credentials,
and a real vault password. The labs teach the
mechanics; production use is out of scope for this
series.

## What if I break something I cannot fix?

Run the lab's `fix_it.py`, or `python labs/reset-all.py`
to restore all the playbooks. `docker compose down`
wipes the fleet and starts fresh.

## Where do I start?

Lab 00. The capstone pulls the other labs together.

Next: [Glossary](Glossary)
