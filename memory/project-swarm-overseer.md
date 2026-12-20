---
name: project-swarm-overseer
description: Claude is the scheduled overseer (监工) of the Bittensor swarm since 2026-12-16; charter, authority limits, trigger id
metadata:
  type: project
---

The user (2026-12-16) asked Claude to act as overseer: look at the swarm on a schedule and adjust it in time. Charter and checklist: `~/lab/swarm/OVERSEER.md`; log: `~/lab/swarm/overseer_log.md`. A recurring scheduled task (trigger `trig_01VtbfZgBVKFSVkztZH7ze8A`, every 2 h at :55 UTC) fires into the main session.

**Authority:** may change models, architecture (add/remove roles, prompts, tools, thresholds, dashboard) and press the emergency STOP (`touch /srv/swarm/control/STOP`) on its own; **any budget change needs the user's approval** (user edits budget.json), as do wallet/finance code and limits, live switch, approving spends (only via the user's own message with proposal id + check code, see [[feedback-swarm-spend-approval]]), new keys/services.

**Why:** the user wants continuous supervision without watching the dashboard; real money is involved and the agents are Haiku models with ~38% wrong evidence labels.

**How to apply:** on every scheduled check read OVERSEER.md first; report problems before actions; no sudo here, so deploys need the user to run `sudo bash ~/lab/swarm/bin/continuous.sh on` unless they installed narrow sudo rules. Never read .env/finance.env. Related: [[project-swarm]].

**Update 2026-12-16:** the narrow sudo rule (stop/start/restart swarm-team only) is installed and verified; deploys still need the user.

**Update 2026-12-20 (cost redesign):** the checklist is now a script (`~/lab/swarm/bin/overseer_check.sh`, swarm/overseer_check.py) run by USER-level systemd timers (swarm-overseer-check.timer every 4 h at :50 SGT; swarm-autostart.timer daily 00:05 SGT starts swarm-team after a cap stop). The model-side trigger (every 4 h at :55 SGT) only relays `overseer_check.sh --last` in ONE tool call and replies one line when "正常". Reason: a check in the long main session cost ~$3.8 (the ~810k-token context was re-cached each time, the gap exceeded the cache TTL). Don't add extra tool calls to the relay.
