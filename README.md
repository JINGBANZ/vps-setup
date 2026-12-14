# VPS Setup

Set up a Debian or Ubuntu VPS or a Mac mini for remote development with Codex and Claude Code. Both platforms use the same interactive installer.

## Features

| Feature | Platforms | What setup provides |
| --- | --- | --- |
| AI coding | Both | Codex CLI and Claude Code |
| Development tools | Both | Git, GitHub CLI, and optional Node.js via nvm and Bun |
| Remote access | Both | Tailscale for private access and Mosh for unreliable connections |
| Persistent sessions | Both | tmux and a `t task-name` shortcut to create or resume a session in `~/workspace` |
| Web previews | Both, optional | [Publish static HTML over private Tailscale HTTPS](docs/preview-service.md), with a publishing skill for both agents |
| Server security | Linux | UFW, Fail2ban, automatic security updates, and SSH password hardening when your account has an authorized key |
| Tailscale SSH hardening | Linux | Disable forwarding through Tailscale's built-in SSH server |
| Disk guard | Linux | Cap system logs and clean Docker build cache and dangling images when disk space runs low |
| CI and database | Linux, optional | A self-hosted GitHub Actions runner or a local PostgreSQL service |

## Quick start

Run this on the target machine from your regular account in a terminal or interactive SSH session. Setup requests elevated access when needed.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/JINGBANZ/vps-setup/main/bootstrap.sh)"
```

Use the arrow keys to move, **Space** to toggle features, and **Enter** to review the plan. Choose **Apply** to proceed. Rerun the same command to pick up missing tools or update managed settings.

- On Linux, set `SSH_PORT` before setup if your SSH port differs from 22. Keep a backup access path when applying Tailscale SSH hardening because restarting Tailscale can disconnect your session.
- The Actions runner requires `GH_RUNNER_REPO=owner/repo` and either a GitHub CLI login with admin access to that repo or `GH_RUNNER_TOKEN`. Use it with trusted repositories because workflows execute on the server.
- On a Mac mini, Remote Login, power settings, and Tailscale service startup are manual. [Mac mini setup guide](macos/README.md)

## After setup

- Open a new shell to load the tool paths and `t` shortcut. Set `WORKSPACE_DIR` at setup time to change where new tmux sessions start. [Bash and Zsh setup details](docs/shell-startup.md)
- Run `codex` or `claude` to sign in. On Linux, run `sudo tailscale up` to join your Tailscale network when needed.

### GitHub authentication

Interactive setup offers GitHub sign-in after a successful change if your current login is unavailable. You can also sign in later with `gh auth login`, then run `gh auth setup-git` to configure Git for HTTPS. On macOS, run `security unlock-keychain` first if your Keychain is locked.

## Preview or automate

Append options after `--` in the quick-start command.

| Options | Result |
| --- | --- |
| `-- --check` | Show installed tools and repair details |
| `-- --select mosh,tmux,shortcut --dry-run` | Preview a plan without applying it |
| `-- --select mosh,tmux,shortcut --yes` | Apply an explicit selection without menu confirmation |
| `-- --help` | List all options and feature IDs |
