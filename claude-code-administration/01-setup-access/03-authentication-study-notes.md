# Authentication — Study Notes

> **Source:** [Authentication – Claude Code Docs](https://code.claude.com/docs/en/authentication)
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

### Log in to Claude Code
Run `claude`; the first launch opens a browser login. It's skipped if you approve an `ANTHROPIC_API_KEY` or already ran `claude auth login` (or a dev container kept credentials in a volume). If the browser doesn't open, copy the URL with a key press; if a code is shown, paste it in the terminal. Account types: Pro/Max/Ultra, Teams/Enterprise, Console (with or without a key), cloud providers (env vars, or the "3rd-party platform" wizard for Bedrock and Agent Platform), a self-hosted Claude apps gateway (corporate SSO), and Enterprise Admin Console sign-in via `claude auth login`. `/logout` signs out and resets first-launch setup.

### Login prompt still appears
Causes: expired sign-in; `forceLoginOrgUUID` set (prompt shows regardless of membership); `forceLoginMethod` mismatch (`"claudeai"` ignores old Console API keys, `"console"` ignores claude.ai accounts); versions before v2.1.290 always showed it.

### Multiple accounts
Use `CLAUDE_CONFIG_DIR` per account, e.g. alias `claude-work` pointing at `~/.claude-work`. Each directory holds its own settings, history and login. Caveat: two Console sign-ins aren't separated this way because that credential lives outside the config dir.

### Team authentication
Options: Teams/Enterprise (recommended), Console, Claude apps gateway, Bedrock, Agent Platform, Foundry.
- **Teams**: self-service, SSO, admin tools, server-managed settings; smaller teams. **Enterprise** adds domain capture, role-based permissions, compliance API.
- **Console**: invite users with a **Claude Code role** (only Claude Code keys) or **Developer role** (any key). Users accept, install, log in.

### Sign in without an API key (Console, v2.1.242+)
At `/login` choose Console, then either the recommended OAuth sign-in (stored as an **Anthropic profile**, auto-refreshed) or legacy "create an API key". Keyless option hidden on cloud providers, when `forceLoginOrgUUID` or `forceLoginMethod: "claudeai"` is set, in some `"console"` terminal cases, or when a managed source exists but is unreadable. Unset `ANTHROPIC_API_KEY` first. It writes to `ANTHROPIC_PROFILE`/active/`default` profile, refuses to overwrite a federation profile, signs out any claude.ai login; `/logout` undoes it.

### Stop offering keyless sign-in
Deploy `forceLoginOrgUUID` (your Console org) via MDM, after confirming developers have a role that can create keys. Then: keyless users log out (`claude auth logout` or `ant auth logout`) and re-login to create a key (profile + key together is refused); env/helper credentials are refused; claude.ai logins to unlisted orgs are refused.

### Cloud provider authentication
Follow provider docs, distribute env vars and credential instructions, install.

### Restrict login to your organization
Set `forceLoginMethod` and `forceLoginOrgUUID`. Unlisted claude.ai orgs error/exit at startup. A single Console org ID pre-selects that org — but saved Console credentials aren't org-checked at startup, so don't rely on it for Console. Since v2.1.212 all login paths apply `forceLoginMethod`, but the interactive screen only *pre-selects*. Org check applies to terminal/VS Code/Agent SDK; `claude setup-token` and `/install-github-app` only enforce method; gateway sign-in (`"gateway"`) isn't org-checked. Deploy via device management (server-managed settings only arrive after sign-in); duplicate in server-managed until clients ≥ v2.1.299. Effects: env/helper credentials blocked; cloud sessions blocked only while a stray key exists; profiles/federation not blocked unless a key is also present.

### Restrict API providers (`allowedProviders`, v2.1.285+)
E.g. `["anthropic", "bedrock"]`. Others refused at startup or next request. `"customEndpoint"` for gateways (pin URL in managed `env`). Server-managed-only lists are convenience, not enforcement.

### Credential management
- macOS: Keychain; falls back to `~/.claude/.credentials.json` (0600) if Keychain rejects (e.g. locked over SSH).
- Linux: `~/.claude/.credentials.json` (0600). Windows: `%USERPROFILE%\.claude\.credentials.json`.
- `CLAUDE_CONFIG_DIR` relocates the file and keys the Keychain entry.
- Custom endpoint: `ANTHROPIC_BASE_URL`. Dynamic keys: `apiKeyHelper` (warns over 10 s; fails after three attempts).
- Env/helper credentials apply to CLI, VS Code, Agent SDK, GitHub Actions — not Desktop or cloud sessions (OAuth).

### Check / renew login
`claude auth status --text` (v2.1.318+) shows a "Sign-in ends" window. Use doesn't extend it. `claude -p` warns on stderr under 10 days. Startup warning ~3 days before. After expiry, requests fail or silently fall back to another credential (billed to its org). Matters for unattended sessions.

### Authentication precedence
1. Cloud provider (`CLAUDE_CODE_USE_BEDROCK/VERTEX/FOUNDRY`)
2. `ANTHROPIC_AUTH_TOKEN` (Bearer)
3. `ANTHROPIC_API_KEY` (X-Api-Key; approve once interactively, always used in `-p`)
4. `apiKeyHelper`
5. `CLAUDE_CODE_OAUTH_TOKEN`
6. Anthropic profile / federation
7. `/login` subscription OAuth

A gateway sign-in overrides all of these. A stray API key can override your subscription → `unset ANTHROPIC_API_KEY`, check `/status`. Cloud sessions always use subscription.

### Profiles and federation
Profiles live in `~/.config/anthropic` or `%APPDATA%\Anthropic`. Order: `ANTHROPIC_PROFILE` → federation vars (`ANTHROPIC_FEDERATION_RULE_ID` + `ANTHROPIC_ORGANIZATION_ID`) → active profile (`oidc_federation` ranks above claude.ai; `user_oauth` below a working claude.ai login). A saved `/login` API key wins when `CI` isn't set. Not read in Desktop or cloud sessions. claude.ai-only features unavailable while a profile is selected.

*Flag:* rule 6 says an `ant auth login` profile ranks below `/login` unless named, while the profile table says a named profile ranks above — consistent, but easy to misread alongside the "saved API key wins" note.

### Long-lived token
`claude setup-token` → one-year OAuth token printed (not saved); set `CLAUDE_CODE_OAUTH_TOKEN`. Needs a subscription plan; can't start some remote features; `--bare` mode doesn't read it.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Browser login | OAuth sign-in on first run | Showing your ID at the door |
| 2 | `claude auth login` | Shell command to sign in before a session | Getting your badge early |
| 3 | `/logout` | Sign out and reset first-run setup | Handing back your badge |
| 4 | Claude apps gateway | Self-hosted gateway using your IdP | Company front desk |
| 5 | `CLAUDE_CONFIG_DIR` | Per-account config directory | A separate backpack per school |
| 6 | Claude Code role | Console role limited to Claude Code keys | A key for one door |
| 7 | Developer role | Console role creating any key | A master key |
| 8 | Keyless Console sign-in | OAuth profile instead of API key | A wristband instead of a key |
| 9 | Anthropic profile | Named credential config file | A labeled ID card |
| 10 | Federation credentials | Workload identity exchange | Trading your school ID for a pass |
| 11 | `forceLoginMethod` | Requires a login type | "Only school badges" |
| 12 | `forceLoginOrgUUID` | Requires specific orgs | "Only *our* school" |
| 13 | `allowedProviders` | Allowed API providers | Approved shops list |
| 14 | `customEndpoint` | Provider value for gateways | Your own corner shop |
| 15 | Keychain | Encrypted macOS store | A locked safe |
| 16 | `.credentials.json` | File store, mode 0600 | A locked diary |
| 17 | `ANTHROPIC_BASE_URL` | Custom API endpoint | Different post office |
| 18 | `apiKeyHelper` | Script that returns a key | A friend who fetches the key |
| 19 | `ANTHROPIC_AUTH_TOKEN` | Bearer token env var | A pass for the gatekeeper |
| 20 | `ANTHROPIC_API_KEY` | X-Api-Key env var | A key under the mat |
| 21 | `CLAUDE_CODE_OAUTH_TOKEN` | Long-lived token for CI | A year-long ticket |
| 22 | `claude setup-token` | Mints that token | Printing the ticket |
| 23 | Auth precedence | Order credentials are chosen | Who gets picked first |
| 24 | `claude auth status --text` | Shows sign-in end window | Checking ticket expiry |
| 25 | Expiry fallback | Uses another saved credential | Using a sibling's ticket (their bill) |
| 26 | `oidc_federation` vs `user_oauth` | Profile auth modes | Machine pass vs person pass |
| 27 | `/status` | Shows active credential | "Which badge am I wearing?" |

## Frameworks and mental models

**1. Credential precedence ladder**
```
Cloud flag → AUTH_TOKEN → API_KEY → apiKeyHelper → OAUTH_TOKEN → profile/federation → /login
(gateway sign-in trumps all)
```

**2. Who should use what**

| Situation | Method |
|---|---|
| Individual | Pro/Max/Ultra `/login` |
| Most teams | Teams/Enterprise |
| API billing | Console (keyless recommended) |
| AWS/GCP/Azure | Cloud provider env vars |
| CI | `CLAUDE_CODE_OAUTH_TOKEN` or API key |
| Rotating secrets | `apiKeyHelper` |

**3. Login restriction effects**

| Credential | With `forceLogin*` set |
|---|---|
| Env/helper key | Blocked |
| Cloud provider | OK unless stray key present |
| Profile/federation | OK unless stray key present |
| claude.ai other org | Refused |
| Saved Console login | Not org-checked |

**4. Where org check applies**

| Path | Method | Org |
|---|---|---|
| Terminal / VS Code / SDK | ✔ | ✔ |
| `setup-token`, `/install-github-app` | ✔ | ✘ |
| Gateway | selects | ✘ |

**5. Credential storage**

| OS | Location |
|---|---|
| macOS | Keychain (fallback file) |
| Linux | `~/.claude/.credentials.json` |
| Windows | `%USERPROFILE%\.claude\.credentials.json` |

**6. Login lifecycle**
```
login → (auth status shows end window) → 3-day warning → /login renew → else expired/fallback
```

## Short quotes
1. "Logging out also resets your first-launch setup state" — *Log in to Claude Code*
2. "Don't rely on forceLoginOrgUUID to restrict the organization for Console logins." — *Restrict login to your organization*
3. "Using Claude Code doesn't extend the login." — *Check when a stored login ends*
4. "It does not save the token anywhere" — *Generate a long-lived token*

## Q&A
1. **When is the browser login skipped?** Approved `ANTHROPIC_API_KEY`, or a prior `claude auth login`.
2. **How do you use work and personal accounts?** Separate `CLAUDE_CONFIG_DIR` per account.
3. **What can't separate config dirs isolate?** Two Console sign-ins.
4. **Claude Code role vs Developer role?** Claude Code keys only vs any key.
5. **What does keyless Console sign-in store?** An OAuth Anthropic profile, no key.
6. **Minimum version for keyless?** v2.1.242.
7. **How do you stop keyless sign-in?** Deploy `forceLoginOrgUUID` via MDM.
8. **Why deploy login keys by MDM?** Server-managed settings arrive only after sign-in.
9. **Does `forceLoginOrgUUID` protect Console logins?** No.
10. **What does `allowedProviders` need for a gateway?** `"customEndpoint"` + managed env URL.
11. **macOS fallback when Keychain is locked?** `~/.claude/.credentials.json` (0600).
12. **apiKeyHelper slow threshold?** 10 seconds.
13. **Highest-precedence credential?** Cloud provider flags (gateway sign-in overrides all).
14. **Why might a subscriber get auth errors?** A stray `ANTHROPIC_API_KEY` for a disabled org.
15. **How do you check login expiry?** `claude auth status --text`.
16. **Token for CI?** `claude setup-token` → `CLAUDE_CODE_OAUTH_TOKEN` (one year).
17. **Does `--bare` read the OAuth token?** No; use an API key.
18. **Do Desktop/cloud sessions use apiKeyHelper?** No, they use OAuth.

## Flashcards

| Front | Back |
|---|---|
| Sign out | `/logout` |
| Pre-sign-in command | `claude auth login` |
| Multi-account var | `CLAUDE_CONFIG_DIR` |
| Bearer header var | `ANTHROPIC_AUTH_TOKEN` |
| X-Api-Key var | `ANTHROPIC_API_KEY` |
| CI token var | `CLAUDE_CODE_OAUTH_TOKEN` |
| Mint CI token | `claude setup-token` |
| Token lifetime | One year |
| Dynamic key script | `apiKeyHelper` |
| Custom endpoint var | `ANTHROPIC_BASE_URL` |
| Login method key | `forceLoginMethod` |
| Login org key | `forceLoginOrgUUID` |
| Provider allowlist | `allowedProviders` |
| Gateway provider value | `customEndpoint` |
| Named profile var | `ANTHROPIC_PROFILE` |
| Federation vars | `ANTHROPIC_FEDERATION_RULE_ID` + `ANTHROPIC_ORGANIZATION_ID` |
| Profile dir (mac/Linux) | `~/.config/anthropic` |
| Linux creds file mode | 0600 |
| Expiry check | `claude auth status --text` |
| Expiry warning lead | ~3 days |
| Keyless min version | v2.1.242 |
| `allowedProviders` min version | v2.1.285 |
| Bedrock switch | `CLAUDE_CODE_USE_BEDROCK` |
| Lowest precedence | `/login` subscription OAuth |
| Toggle approved key | `/config` → Use custom API key |
