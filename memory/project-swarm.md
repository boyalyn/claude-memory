---
name: project-swarm
description: "Bittensor agent swarm in ~/lab/swarm (built 2026-12-12, dry-run only): roles, hard rules, dashboard URL, missing setup steps"
metadata:
  node_type: memory
  type: project
  originSessionId: b8b32947-09c8-5e9d-82fe-4188c057fbbb
  modified: 2026-12-12T11:16:10.590Z
---

Built 2026-12-12 on boya-server at the user's request; only dry-run so far (no API key, no wallet, no cron).
- Goal set by the user: find a sustainable money route anywhere in Bittensor; start from SUBNET_SCAN.md + SN101_STATS.md (copied to ~/lab/swarm/seeds/). User gave up SN101 the same day.
- User-specified design: supervisor/critic/engineer claude-sonnet-5-5, researcher claude-haiku-5-5 (no known price -> code falls back to claude-haiku-4-5), weekly review claude-opus-5-5; budgets research $1/day, experiment $5/day (SGT day) in budget.json, changed only by the user; switch to experiment needs written proposal (> $5/day net evidence, TAO cost, failure criteria) + critic signature; 7 days no progress -> back to research; budget requests pushed via Jarvis; lessons per role, Brier, weekly prompt review with versions + revert; finance = plain code, coldkey "swarm", whitelist register/new hotkey/stake-unstake own hotkeys, no transfers, dry-run until funded; STOP file; no multi-miner farming.
- Dashboard: https://boya-server.tail8bd3c4.ts.net:8450 (tailscale serve tailnet-only -> 127.0.0.1:8790, user systemd unit swarm-dashboard). Existing serve entries: 443 -> 8765 tailnet, 8443 -> 8766 FUNNEL (not mine).
- No root possible for me (sudo needs password; apparmor blocks unprivileged userns), so agent scripts refuse to run while the process can read /home/boya/.ssh or wallets; user must create users `swarm` + `swarmfin` (sudo) before a real start. Steps listed in ~/lab/swarm/README.md.
- Tests: scratchpad test_rules.py, 16/16 passed (cap, STOP, tamper, phase rules, tool limits). Dashboard not visually checked on phone (no browser on boya-server).
Related: [[project-bittensor]], [[project-sn101-prep]], [[reference-tailscale]], [[reference-home-server]]
- 2026-12-14: user said "run it". Prepared `sudo bash ~/lab/swarm/bin/setup_root.sh` (not yet run; needs the user's sudo + key + coldkey password). Production copy will be /srv/swarm (root-owned code, swarm owns state/shared/work/prompts, swarmfin owns finance/ + wallet + /home/swarmfin/finance.env). STOP switch moved to control/STOP (bin/stop.sh / bin/start.sh, no sudo). Dashboard unit auto-serves /srv/swarm once it exists. Re-running setup_root.sh deploys code changes from ~/lab/swarm and keeps state.
