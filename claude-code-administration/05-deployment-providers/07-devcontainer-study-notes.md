# Development Containers — Study Notes

> **Source:** [Development containers – Claude Code Docs](https://code.claude.com/docs/en/devcontainer)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Why dev containers
A dev container gives every engineer the same isolated environment. With Claude Code inside, Claude's commands run in the container, while file edits show up in your local repo. Topics: install, persisting auth, org policy, egress limits, prompt-free runs.

**Security warning:** with `--dangerously-skip-permissions`, a malicious project can still exfiltrate anything in the container, including credentials under `~/.claude`. Use only trusted repos, monitor activity, and don't mount host secrets like `~/.ssh`; prefer scoped, short-lived tokens.

### Add Claude Code
Use the Dev Container Feature `ghcr.io/anthropics/devcontainer-features/claude-code:1.0` in `.devcontainer/devcontainer.json` (works with VS Code, Codespaces, JetBrains; VS Code/Codespaces also get the extension).
- The `:1.0` tag pins the **install script**, not the CLI; the latest CLI installs and auto-updates.
- The feature installs Node.js if missing; if that fails ("Failed to install Node.js and npm"), add `ghcr.io/devcontainers/features/node:1` before it.
- Rebuild (VS Code: *Dev Containers: Rebuild Container*), then run `claude` and sign in.
- Anthropic accounts sign in via browser; Bedrock/Agent Platform/Foundry use cloud credentials passed as env vars (`containerEnv`, Codespaces secrets, workload identity) rather than mounted files.
- If the browser doesn't open or hits a localhost error, copy the login URL, sign in, and paste the code back.

### Persist auth and settings
Rebuilds wipe the home dir. Auth, settings and history live in `~/.claude`; account details, personal MCP servers and project trust live in `~/.claude.json` outside it. Fix: mount a named volume at `~/.claude` **and** set `CLAUDE_CONFIG_DIR` to that path so `.claude.json` lands in the volume. Adjust `/home/node` to your `remoteUser`'s home; merge into existing `containerEnv`. Repeated first-launch setup = missing `CLAUDE_CONFIG_DIR`. Per-project isolation: add `${devcontainerId}` to the volume name. Codespaces: survives stop/start but not rebuild; use `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` secrets.

### Enforce org policy
Copy a `managed-settings.json` to `/etc/claude-code/` in the Dockerfile (highest precedence on Linux). But repo writers can remove it — for unbypassable policy use server-managed settings or MDM. Env vars in `containerEnv`, e.g. `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` (also disables feature-flag-dependent features) and `DISABLE_AUTOUPDATER=1`. To pin a CLI version, install with `npm install -g @anthropic-ai/claude-code@X.Y.Z` in the Dockerfile instead of the feature. Put shared MCP servers in a repo-root `.mcp.json`, install their binaries in the Dockerfile, and allowlist remote domains.

### Restrict egress
Limit outbound traffic to required domains. The reference container's `init-firewall.sh` does this and needs `NET_ADMIN` and `NET_RAW` via `runArgs` — optional; your own network controls also work.

### Run without prompts
Non-root user + container confinement allow `--dangerously-skip-permissions`; the CLI rejects it as root. Risks: any workspace file (mirrored to host) can change; anything reachable on the network is reachable. Pair with egress limits; consider auto mode for fewer prompts with a classifier. Block bypass with `permissions.disableBypassPermissionsMode: "disable"`.

### Reference container
An example (not a maintained base image) with CLI, firewall, volumes and Zsh. Steps: install prerequisites, clone, reopen in container, run `claude`. Files: `devcontainer.json`, `Dockerfile`, `init-firewall.sh`.

### Next steps
Org setup, server-managed settings, monitoring, network requirements, telemetry, `.claude` directory, sandboxes, security model, permission modes.

> ⚠️ **Source inconsistencies flagged:** The fetched text drops several words (e.g. the exact `remoteUser` value in the volume example, the `${devcontainerId}` sentence, and the `.claude.json` path), so details were inferred from context. Verify against the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Dev container | Spec-defined reproducible container dev environment | Everyone gets the same playroom |
| 2 | Isolation | Commands run inside container, not host | Messy play stays in the playroom |
| 3 | Bind-mounted workspace | Project files shared with host | A window between playroom and house |
| 4 | Dev Containers spec | Standard supported by VS Code, Codespaces, JetBrains | The rulebook all playrooms follow |
| 5 | Dev Container Feature | Reusable install unit in `features` | A ready-made toy kit |
| 6 | `claude-code:1.0` tag | Pins install script, not CLI version | Fixing the box, not the toy inside |
| 7 | Auto-update | CLI updates itself in container by default | The toy upgrades itself |
| 8 | Node feature fallback | `ghcr.io/devcontainers/features/node:1` | Bringing batteries if the kit forgot |
| 9 | Rebuild Container | Recreates container from config | Rebuilding the playroom |
| 10 | Paste-code login | Manual OAuth when browser can't redirect | Reading a secret code off the screen |
| 11 | `containerEnv` | Env vars for the container | Notes taped inside the playroom |
| 12 | Workload identity | Cloud-native credentials without files | The room recognizes you by face |
| 13 | `~/.claude` | Auth, settings, history directory | Claude's backpack |
| 14 | `.claude.json` | Account, personal MCP, trust file | Claude's ID card in your pocket |
| 15 | Named volume | Docker storage that survives rebuilds | A locker outside the playroom |
| 16 | `CLAUDE_CONFIG_DIR` | Relocates config so `.claude.json` persists | Putting the ID card in the locker too |
| 17 | `remoteUser` | Container user account | Who plays in the room |
| 18 | `${devcontainerId}` | Per-project unique volume naming | A locker per project |
| 19 | Codespaces secrets | Secrets exposed as env vars | Keys GitHub hands you at the door |
| 20 | `CLAUDE_CODE_OAUTH_TOKEN` | Token to carry auth across codespaces | A pass that works in every room |
| 21 | `/etc/claude-code/managed-settings.json` | Linux managed settings path | The house rules posted on the wall |
| 22 | Bypassable policy | Dockerfile policy editable by repo writers | Rules a kid can erase |
| 23 | Server-managed settings / MDM | Policy outside the repo | Rules kept in the principal's office |
| 24 | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Turns off telemetry and flags | Closing extra windows |
| 25 | `DISABLE_AUTOUPDATER` | Stops self-update | Freezing the toy's version |
| 26 | npm version pin | `@anthropic-ai/claude-code@X.Y.Z` | Buying one exact toy model |
| 27 | `.mcp.json` | Project-scoped MCP servers | A shared toy list for the project |
| 28 | `init-firewall.sh` | Egress firewall script | A fence around the playroom |
| 29 | `NET_ADMIN` / `NET_RAW` | Capabilities needed for in-container firewall | Permission to build the fence |
| 30 | `--dangerously-skip-permissions` | Runs without approval prompts | No asking before doing |
| 31 | Root rejection | Bypass flag refused as root | Grown-up mode isn't allowed for the boss account |
| 32 | Auto mode | Classifier reviews actions instead of prompts | A robot referee checks each move |
| 33 | `permissions.disableBypassPermissionsMode` | Blocks bypass mode | Hiding the no-asking switch |
| 34 | Reference container | Example config, not maintained base | A sample playroom to copy |

## Frameworks and mental models

**1. Setup flow**
```
Add feature to devcontainer.json → Rebuild → claude → sign in
```

**2. What survives a rebuild?**

| Item | Default | With volume + CLAUDE_CONFIG_DIR |
|---|---|---|
| `~/.claude` | Lost | Kept |
| `.claude.json` | Lost | Kept |
| Codespaces stop/start | Kept | Kept |

**3. Policy strength**

| Delivery | Bypassable by repo writers? |
|---|---|
| Dockerfile copy to `/etc/claude-code` | Yes |
| `containerEnv` | Yes |
| Server-managed / MDM | No |

**4. Defense in depth for bypass mode**
```
Trusted repo + non-root user + no host secrets + egress firewall + monitoring
         → then consider --dangerously-skip-permissions
```

**5. Version control choices**

| Goal | Approach |
|---|---|
| Always latest | Feature (default) |
| Reproducible | npm install pinned + `DISABLE_AUTOUPDATER=1` |

**6. Credentials by provider**

| Provider | How |
|---|---|
| Anthropic | Browser sign-in (or paste code) |
| Bedrock / Agent Platform / Foundry | Env vars, secrets, workload identity |

## Short quotes
1. "Only use dev containers when developing with trusted repositories, and monitor Claude's activities." — *Intro warning*
2. "The CLI rejects this flag when launched as root" — *Run without permission prompts*
3. "a working example rather than a maintained base image" — *Try the reference container*

## Q&A
1. **Where do Claude's commands run in a dev container?** Inside the container; file edits appear in the local repo.
2. **What does the feature's `:1.0` tag pin?** The install script, not the CLI.
3. **Node install failed — fix?** Add the Node feature before the Claude Code feature.
4. **How do cloud-provider users authenticate?** Env vars via `containerEnv`, secrets or workload identity — not mounted files.
5. **Browser login fails in container — what now?** Copy the URL, sign in elsewhere, paste the code.
6. **Why does setup repeat after rebuild?** `CLAUDE_CONFIG_DIR` isn't pointing at the volume, so `.claude.json` is lost.
7. **How to isolate state per project?** Include `${devcontainerId}` in the volume name.
8. **Codespaces persistence?** Survives stop/start, not rebuild; use secrets for tokens.
9. **Where does Linux read managed settings?** `/etc/claude-code/managed-settings.json`.
10. **Why isn't Dockerfile policy enough?** Repo writers can remove it; use server-managed or MDM.
11. **Side effect of disabling nonessential traffic?** Feature-flag-dependent features stop working.
12. **How to pin a CLI version?** npm install a specific version plus `DISABLE_AUTOUPDATER=1`.
13. **What capabilities does the firewall need?** `NET_ADMIN` and `NET_RAW`.
14. **Is the firewall required?** No, optional.
15. **Why is bypass mode still risky?** It can modify host-visible files and reach permitted network.
16. **How to forbid bypass?** `permissions.disableBypassPermissionsMode: "disable"`.
17. **Gentler alternative to bypass?** Auto mode.
18. **Three reference files?** `devcontainer.json`, `Dockerfile`, `init-firewall.sh`.

## Flashcards

| Front | Back |
|---|---|
| Feature ID | `ghcr.io/anthropics/devcontainer-features/claude-code:1.0` |
| Config file | `.devcontainer/devcontainer.json` |
| Node fallback feature | `ghcr.io/devcontainers/features/node:1` |
| VS Code rebuild command | Dev Containers: Rebuild Container |
| Persist config var | `CLAUDE_CONFIG_DIR` |
| Volume target | `~/.claude` of remoteUser |
| Per-project volume | `${devcontainerId}` |
| Codespaces auth secret | `ANTHROPIC_API_KEY` / `CLAUDE_CODE_OAUTH_TOKEN` |
| Managed settings path | `/etc/claude-code/managed-settings.json` |
| Unbypassable policy | Server-managed settings or MDM |
| Stop updates | `DISABLE_AUTOUPDATER=1` |
| Telemetry off | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` |
| Pin CLI | `npm install -g @anthropic-ai/claude-code@X.Y.Z` |
| Shared MCP file | `.mcp.json` at repo root |
| Firewall script | `init-firewall.sh` |
| Firewall caps | `NET_ADMIN`, `NET_RAW` |
| Bypass flag | `--dangerously-skip-permissions` |
| Bypass as root | Rejected |
| Disable bypass | `permissions.disableBypassPermissionsMode: "disable"` |
| Don't mount | `~/.ssh`, cloud credential files |
| Safer alternative | Auto mode |
