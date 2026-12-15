# Claude Code with GitHub Enterprise Server — Study Notes

> **Source:** [Claude Code with GitHub Enterprise Server – Claude Code Docs](https://code.claude.com/docs/en/github-enterprise-server)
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

### What it is
GHES support (Team and Enterprise plans) lets Claude Code work with repos on your self-hosted GitHub instead of github.com. An Owner connects the instance once, and developers then get cloud sessions and automated code review with no per-repo setup. GHES-hosted plugin marketplaces also work, but the credentials needed depend on the surface.

### Feature support
- **Supported:** cloud sessions (`claude --cloud` or claude.ai/code), Code Review, Claude Security (public beta for Enterprise), teleport (`--teleport`), plugin marketplaces, and GitHub Actions (manual workflow setup only).
- **Not supported:** contribution metrics (need github.com, though the usage analytics still cover GHES work), the GitHub MCP server, and `/install-github-app`.

### Admin setup (Owner or Primary Owner, plus rights to create GitHub Apps on GHES)
1. Organization settings › Git providers › GitHub Enterprise.
2. Connect (or Add instance) → Set up automatically. Enter a display name (≤20 chars) and the hostname (e.g. `github.example.com`). You can also paste a CA cert for a private CA.
3. Continue to GitHub Enterprise. Review the pre-filled manifest → Create GitHub App. Credentials are stored automatically.
4. Install the app on the repos or orgs you choose. You can start small.
5. Organization settings › Claude Ship → enable Code Review for those repos.

### App permissions (paraphrased)
Read/write on Contents, Pull requests, Issues, Checks and Repository hooks (hooks are for auto-syncing marketplaces). Read on Actions, Commit statuses, Merge queues, Metadata and Organization members. Webhook events cover PRs, reviews, comments, check suites, merge groups and releases. You can leave out the merge-queue permission and event, and the core features still work.
- Manifests apply only when the app is created. Older apps need the permissions added by hand, and each installation owner must approve them.

### Manual setup
When the redirect is blocked: choose **Add manually**, create the app yourself, then enter the hostname and port, app ID, client ID and secret, webhook secret and private key. Optional fields: CA cert and read-replica hosts. After saving, use More options › **Copy webhook URL** and paste it into the app with the same webhook secret.

### Network
Anthropic-hosted sessions need to reach GHES, so allowlist Anthropic's IPs. Self-hosted runner sessions clone from inside your network, but hosted pre-session steps (like the repo picker) still need GHES to be reachable from Anthropic.

### Developer workflow
Clone from GHES (`git clone git@github.example.com:platform/api-service.git`) and run `claude --cloud "…"`. The host is detected from the git remote, and the session pushes to a branch. `claude --teleport` pulls a cloud session local after checking it's the same GHES repo.

### Plugin marketplaces on GHES
- **CLI/desktop and managed `extraKnownMarketplaces`:** cloned locally with the machine's git credentials.
- **claude.ai org plugin settings:** the backend syncs via the GitHub App, so nothing is needed per user. The adding Owner must have their own GHES account connected.
- **claude.ai user settings:** each user needs their own GHES connection. One user's connection, including the Owner's, doesn't cover anyone else.
- **Cloud sessions:** unreliable for GHES marketplaces. Use the other paths.
- `owner/repo` shorthand always means github.com, so use full URLs. HTTPS with a credential helper is preferred. SSH needs the host in `known_hosts`, because git runs non-interactively.
- Allowlisting: `strictKnownMarketplaces` with `"source": "hostPattern"` and a regex for your host.

### Limitations and workarounds
Replace `/install-github-app` with the admin flow and adapt the Actions workflow manually. Instead of the GitHub MCP server, use `gh` after `gh auth login --hostname github.example.com`.

### Troubleshooting
- **Clone fails:** check the Owner setup, the app is installed on the repo, and the hostname matches. "Authentication failed…" means you need to connect your own GHES account from the repo picker.
- **Policy error on marketplace add:** ask your admin for a hostPattern entry.
- **"Marketplace couldn't be added" on claude.ai:** your GHES account isn't connected. Note that "Connect to GitHub" on the Browse tab only means github.com. Connect through the repo picker or Git providers, or have an Owner add it org-wide. "Repository not found…" usually means the same thing.
- **Timeouts:** check the firewall allows Anthropic's IPs. For self-hosted runners, check the runner's own network path.
- **Second connection test fails:** allow *all* Anthropic IPs, or retry. "Could not run" means retry later.
- **"Unable to get organization UUID":** `/login` with a Team or Enterprise account.

*Source notes:* the webhook-events sentence is garbled in the fetched text (event names run together, and the guidance on omitting merge-queue items is partly cut). The permissions table says Organization members is used for "matching the Claude GitHub App on github.com", which reads oddly for a GHES app. I interpret it as keeping parity with the github.com app.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | GHES | Self-hosted GitHub Enterprise Server | Your own private GitHub at home |
| 2 | One-time Owner connect | Admin links the instance for the whole org | A grown-up opens the gate once |
| 3 | Cloud sessions on GHES | `claude --cloud` against GHES repos | Claude works on your home repo from the cloud |
| 4 | Teleport | `claude --teleport` brings a cloud session local | Beam the work back to your desk |
| 5 | Claude Security | Security product, public beta for Enterprise | A guard dog for code |
| 6 | Contribution metrics gap | Needs github.com; usage metrics still work | One scoreboard doesn't count here |
| 7 | GitHub MCP gap | Doesn't work on GHES; use `gh` | One tool doesn't fit; use another |
| 8 | Git providers page | Org settings section for GHES | The connections room |
| 9 | GitHub App manifest | Pre-filled app config created in one click | A form already filled in |
| 10 | Custom CA certificate | For private or self-signed TLS | Telling Claude your homemade ID is real |
| 11 | App installation | Choose repos or orgs Claude can access | Giving keys to some rooms only |
| 12 | Contents read/write | Clone and push | Read and write the books |
| 13 | Checks permission | Post Code Review check runs | Hanging the report card |
| 14 | Repository hooks | Webhook for marketplace auto-sync | A bell when the shelf changes |
| 15 | Merge queues permission | Read merge-group commits (optional) | Peeking at the waiting line |
| 16 | Manifest is creation-only | Old apps need manual permission updates | The form only counts the first time |
| 17 | Manual setup | Enter app credentials yourself | Building the key by hand |
| 18 | Webhook URL / secret | Claude-generated URL plus shared secret | Address and password for messages |
| 19 | IP allowlist | Firewall must admit Anthropic's IPs | Putting Claude on the guest list |
| 20 | Self-hosted runner | Session clones inside your network | Claude works from inside your house |
| 21 | Pre-session flows | Repo picker etc. run on Anthropic's side | The front desk is still outside |
| 22 | Host detection | GHES host read from the git remote | Claude reads the address on the box |
| 23 | `extraKnownMarketplaces` | Pre-registers marketplaces | Shelves already set up |
| 24 | Per-user GHES connection | Needed for user-added claude.ai marketplaces | Everyone needs their own badge |
| 25 | Org plugin settings | Owner adds; App syncs for everyone | One badge for the whole class |
| 26 | Full git URL rule | `owner/repo` always resolves to github.com | Write the full address |
| 27 | HTTPS + credential helper | Preferred for non-interactive clones | The easy door |
| 28 | `known_hosts` | SSH host trust file | List of friends' houses |
| 29 | `strictKnownMarketplaces` hostPattern | Regex allowlist for a GHES host | Only shelves from this street |
| 30 | `gh auth login --hostname` | Authenticate gh CLI to GHES | Logging in to your home GitHub |
| 31 | Second connection test | Simulates hosted-session access | A second knock from the cloud side |
| 32 | Organization UUID error | Not signed in with a Team/Enterprise account | Wrong club card |

## Frameworks and mental models

**1. Admin setup path**
```
Git providers → Connect → Set up automatically → Create GitHub App → Install on repos → Enable Code Review
```

**2. Feature support at a glance**

| ✅ Works | ❌ Doesn't |
|---|---|
| Cloud sessions, teleport | Contribution metrics |
| Code Review, Claude Security | GitHub MCP server |
| Marketplaces, Actions (manual) | `/install-github-app` |

**3. Marketplace credential matrix**

| Added via | Who needs what |
|---|---|
| CLI / desktop / managed settings | Machine git access to GHES |
| claude.ai org settings | Owner's own GHES connection at add time only |
| claude.ai user settings | Each user's own GHES connection |
| Cloud sessions | Unreliable — avoid |

**4. Network reachability**

| Session type | GHES must be reachable from |
|---|---|
| Anthropic-hosted | Anthropic IPs |
| Self-hosted runner | Your runner, plus Anthropic for pre-session flows |

**5. Debug ladder for clone failures**
```
Owner setup done? → App installed on repo? → Hostname matches remote? → Your GHES account connected? → Firewall allows Anthropic IPs?
```

## Short quotes
1. "The GitHub MCP server does not work with GHES instances" — *What works with GitHub Enterprise Server*
2. "GitHub applies a manifest only when the app is created" — *Update an existing app*
3. "owner/repo shorthand always resolves to github.com." — *Add a GHES marketplace*
4. "one user's connection, including the Owner's, does not cover anyone else." — *Plugin marketplaces on GHES*

## Q&A
1. **Which plans support GHES?** Team and Enterprise.
2. **Who can connect the instance?** An Owner or Primary Owner who can create GitHub Apps on GHES.
3. **Which features aren't supported?** Contribution metrics, the GitHub MCP server and `/install-github-app`.
4. **How are GitHub Actions handled?** Supported, but you set up the workflow manually.
5. **What if the redirect flow is blocked?** Use Add manually, then copy the webhook URL into the app.
6. **My old app lacks new permissions. Why?** Manifests apply only at creation, so add them by hand and have installation owners approve.
7. **Why must GHES be reachable from Anthropic even with self-hosted runners?** Pre-session flows like the repo picker run on Anthropic's side.
8. **How does Claude know my GHES host?** From the git remote in your working directory.
9. **How do I add a GHES marketplace?** `/plugin marketplace add https://github.example.com/…/repo.git`, using a full URL.
10. **Why might SSH marketplace URLs fail?** Git runs non-interactively and rejects hosts not in `known_hosts`.
11. **How do I allowlist all GHES marketplaces?** `strictKnownMarketplaces` with a hostPattern regex.
12. **Do cloud sessions reliably install GHES marketplaces?** No, use the CLI, managed settings or claude.ai.
13. **What replaces the GitHub MCP server?** The `gh` CLI after `gh auth login --hostname <host>`.
14. **"Authentication failed while accessing the repository"?** Connect your own GHES account from the repo picker.
15. **"Marketplace couldn't be added" on claude.ai?** Your GHES account isn't connected. The Browse tab's GitHub connect only covers github.com.
16. **Second connection test fails?** Allow all Anthropic IPs, or retry later.
17. **"Unable to get organization UUID"?** `/login` with a Team or Enterprise account.

## Flashcards

| Front | Back |
|---|---|
| GHES plans | Team, Enterprise |
| Setup location | Organization settings › Git providers |
| Display name limit | 20 characters |
| Enable reviews location | Organization settings › Claude Ship |
| Cloud session command | `claude --cloud "…"` |
| Pull cloud session local | `claude --teleport` |
| Unsupported MCP | GitHub MCP server |
| Unsupported command | `/install-github-app` |
| Manifest applies | Only at app creation |
| Manual-setup URL step | More options › Copy webhook URL |
| Optional app items | Merge queues permission and event |
| Pre-register marketplaces key | `extraKnownMarketplaces` |
| Allowlist key | `strictKnownMarketplaces` |
| Allowlist source type | `hostPattern` |
| Shorthand resolves to | github.com |
| Preferred marketplace URL | HTTPS + credential helper |
| gh auth for GHES | `gh auth login --hostname <host>` |
| Org UUID error fix | `/login` with a Team/Enterprise account |
