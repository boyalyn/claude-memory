---
name: reference-home-server
description: User's home server boya-server (LAN, behind CGNAT) running Claude Code Remote Control as their pocket dev machine
metadata:
  type: reference
---

Host alias `boya-server-home` in ~/.ssh/config: 192.168.1.65, user `boya`. It's on the home LAN only, reachable when the user's Mac is at home. A static public IP failed before, most likely CGNAT; it isn't needed. Hardware: Intel N100 4 cores, 16 GB RAM, 98 GB disk, no GPU, Ubuntu 24.04. sudo needs the user's password (I don't have it). python3, git and tmux are installed; there is no docker, node or Tailscale.

Purpose: the user's "pocket computer". From the iPhone Claude app (Code tab), they drive Claude Code running there to design experiments, test ideas and build agents. It's deliberately separate from the Hetzner trading box, so there are no broker or trading secrets on it.

Setup (2026-10-06):
- Claude Code installed at ~/.local/bin/claude and logged in with `claude auth login` (full scope). setup-token tokens can't do Remote Control.
- Workspace ~/lab (git init'd, trusted).
- User systemd service ~/.config/systemd/user/claude-rc.service runs ~/bin/claude-rc.sh inside tmux session `lab`: `claude remote-control --name home-lab --spawn same-dir --permission-mode default`.
- linger is enabled, so it starts at boot. Restart=always; auto-restart was verified (~1.5 min). Exits are logged to ~/.claude-rc.log. A reboot hasn't been tested yet.
- Inspect with `tmux attach -t lab` or `systemctl --user status claude-rc`.

Gotchas:
- `pkill -f "claude remote-control"` over ssh kills the ssh shell too, because its own command line matches.
- Starting a second server right after killing one in the same folder fails; ExecStartPre now waits.
- Trusted Devices didn't appear editable for the user's Pro account. Meanwhile, keep permission prompts on (default mode).

Plan discussed (not built): a Telegram "butler" bot as the single entry point. The digest bot gets upgraded and dispatches to digest / trading read-only / dev agent on this box. The trading bot stays independent for the kill switch. Related: [[project-tech-digest]], [[project-status]].

## 2026-12-09: user stopped almost everything (user: tasks finished, "都停了")
Still running: claude-rc (Remote Control) and tailscaled (user unit, userspace; Tailscale IS on this box now). Everything below was stopped by me at the user's request; no data deleted.
- crontab: every line commented out with `# DISABLED 2026-12-09 ...` (to-do digest + lastcall, weekly housekeeping report, 23:15 nose-rinse nudge, 30-min session digests). Session digests were RE-ENABLED the same day (user asked); they are the only active cron line. Backups ~/.claude/crontab.bak-20261209 (before to-do lines) and ~/.claude/crontab.bak-20261209-all. Restore = remove the prefix.
- desire-lab (system units, user typed the sudo password): seeker, desire-world, desire-gateway, desire-courier, desire-dashboard, desire-judge, desire-data.timer stopped + disabled. desire-firewall kept enabled on purpose (seeker Requires it). /srv/seeker (loop image /var/lib/desire-lab/seeker.img) still mounted. Restore: `sudo systemctl enable --now seeker.service desire-world.service desire-gateway.service desire-courier.service desire-dashboard.service`.
- sn101-judge (user unit): stopped + disabled. Restore: `systemctl --user enable --now sn101-judge.service`.
- shopping-mcp (user unit, ~/lab/shopping_mcp, Shopee/Amazon buying MCP + phone console :8765): stopped + disabled; disable also deleted the symlink ~/.config/systemd/user/shopping-mcp.service (source ~/lab/deploy/shopping-mcp.service kept). Restore: `ln -s ~/lab/deploy/shopping-mcp.service ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now shopping-mcp`. Data ~/.shopping-mcp kept.

## Claude Code login expires about monthly
2026-12-08 the server's Claude Code was logged out (session digests had been failing with OAuth expired since ~2026-11-25); re-logged with `claude auth login` over `ssh -t` (user pastes the code). ~/.claude/.credentials.json: refreshTokenExpiresAt ~1 month after login (2027-01-06 for this login); unknown whether refreshes extend it. Check with `claude auth status`. User was told about `claude setup-token` (1-year token) but per the note above setup-token can't do Remote Control.
- git on the server has no global identity; for commits in ~/claude-memory reuse the last commit's author via `git -c user.name=... -c user.email=...`.

## Local LLM: llama.cpp in ~/llm (2026-12-09, user asked to install + benchmark)
- llama.cpp tag v1.1.1 built from source (CPU, -march=native, no curl) at ~/llm/llama.cpp/build/bin (llama-server, llama-bench, llama-cli). cmake/ninja live in a venv ~/llm/buildtools (no sudo needed). Model: ~/llm/models/Qwen3-4B-Q4_K_M.gguf (official Qwen repo, sha256 verified).
- Measured Qwen3 4B Q4_K_M, 4 threads: generation ~7.2 t/s; prompt processing only ~15-17 t/s (a 1,500-token prompt took 103 s). llama-server with -c 8192 used ~5.3 GB RSS.
- Short chat is fine, long prompts/RAG/agents are too slow here.
- Runs as user service `llama-server.service` (~/.config/systemd/user, enabled, linger → starts at boot, Nice=10, Restart=on-failure): `--host 0.0.0.0 --port 8080 --alias qwen3-4b -c 8192 --parallel 1 --api-key-file ~/llm/api-key` (key file chmod 600; never paste the key into chat). OpenAI-compatible base URL http://192.168.1.65:8080/v1 (verified from the Mac over LAN; requests without the key get 401). Tailnet IP 100.91.204.122:8080 should work from the iPhone (tailscaled is userspace) but is unverified; the Mac is not in the tailnet. Tailscale Funnel only exposes :8766 (claude-code-mcp), not 8080. Idle RSS ~5.2 GB.
- Stop/disable: `systemctl --user disable --now llama-server`.
- Muse reaches it only through the `ask_local_llm` tool of [[project-claude-code-mcp]] (public via Funnel :8443, bearer token); port 8080 itself stays LAN/tailnet-only.
- Pitfall: `ssh boya-server-home cat ~/llm/api-key` without quotes makes the Mac's zsh expand `~` to /Users/boyaliu → empty output. Quote remote paths: `ssh boya-server-home 'cat ~/llm/api-key'`.
