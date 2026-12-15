# Enterprise Network Configuration — Study Notes

> **Source:** [Enterprise network configuration – Claude Code Docs](https://code.claude.com/docs/en/network-config)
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

### Basics
Proxy, CA and mTLS behaviour is driven by environment variables set **before** launch (shell exports are read once at startup). All can also go in `settings.json`. For sign-in, put them in the shell, `~/.claude/settings.json` or managed settings, not project/local settings.

### Proxy configuration
- `HTTPS_PROXY` (preferred), `HTTP_PROXY`, and `NO_PROXY` (space- or comma-separated; `*` bypasses all). Lowercase forms work; first match wins in order `https_proxy`, `HTTPS_PROXY`, `http_proxy`, `HTTP_PROXY`.
- Loopback WebSockets never go through the proxy. **SOCKS is not supported.**
- Basic auth: embed `user:pass@` in the proxy URL, but avoid hardcoding. NTLM/Kerberos → use an LLM gateway that supports them.
- In Desktop-managed sessions, proxy vars are read only from managed settings and `~/.claude/settings.json`.

### CA certificate store
Default trusts bundled Mozilla CAs **and** the OS store (OS store needs `tls.getCACertificates` — native installer, or Node ≥ 22.15 for npm). TLS-inspection proxies work if their root is in the OS store. If such a proxy breaks gzip bodies, a variable turns off request compression. `CLAUDE_CODE_CERT_STORE` = `bundled`, `system`, or `bundled,system` (default); no dedicated settings key — use the `env` block.

### Custom CA
`NODE_EXTRA_CA_CERTS=/path/ca.pem`. Two warnings indicate a partially or wholly unreadable file; the warning text explains the fix.

### mTLS
`CLAUDE_CODE_CLIENT_CERT`, `CLAUDE_CODE_CLIENT_KEY`, optional `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE`. Files are read at startup and re-read when settings are applied, and (since v2.1.232) after connection-level failures (reset, TLS handshake error) with a retry. Rotation: replace files in place, no restart. Notes:
- No file watching — pickup happens on a qualifying failure or next settings apply.
- HTTP-error rejections after rotation → restart.
- Mismatched half-written pair → keep old pair, retry later.
- OTLP exporters keep their first cert → restart.
- `CLAUDE_CODE_DISABLE_MTLS_RELOAD_ON_STALE_CONNECTION=1` turns off the failure re-read.
- Log line "Stale connection — reloaded rotated mTLS client material" confirms (absence isn't proof of failure). Rotate before expiry.
- Cloud sessions ignore cert/key/CA/TLS-reject/OAuth-scope vars from settings `env`. Desktop-managed sessions accept them (except `CLAUDE_CODE_OAUTH_SCOPES`) from user/managed settings but not repo settings, so a repo can't redirect TLS/proxy.

### Verify your configuration
Unparseable proxy URLs from shell or user settings stop launch. Always write full URLs (`http://host:port`), since non-terminal launches (Desktop, SDK, cron) may tolerate a bare host:port differently. Use `claude --debug` (logs to `~/.claude/debug/<session-id>.txt` or `--debug-file`) and look for "CA certs: Appended…" and "mTLS: Loaded…" lines, or "Failed to read/load". `/status` shows Proxy, mTLS cert/key rows (only if loaded), and Additional CA cert(s) (path only — not verified).

### Background agents
A per-user supervisor process hosts all `claude agents` sessions and inherits the env of whichever shell started it first. So put network vars in `~/.claude/settings.json` `env`, not shell exports. Corporate launchers: bypassed by fixed-path starts, so configure the launcher setting (or its env var, which wins) via settings; then run `claude daemon stop --any`.

### Streaming idle watchdogs
Four timers abort silent streams so they retry instead of hanging:

| Timer | Fires when | Default |
|---|---|---|
| First-byte deadline | No response headers | 180s direct API; 300s AWS/Bedrock; +1s per 32KB body |
| Event-level watchdog | No parsed events | 300s, all providers |
| Byte-level watchdog | No bytes at all | 180s direct; 300s elsewhere it runs |
| Body idle timeout | No bytes incl. header wait | 5 min, other providers |

Coverage varies (e.g. byte/first-byte don't run on Agent Platform or Foundry; Bedrock opt-in via `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1`). Knobs: `CLAUDE_ENABLE_STREAM_WATCHDOG`, `CLAUDE_ENABLE_BYTE_WATCHDOG`, `CLAUDE_STREAM_IDLE_TIMEOUT_MS` (min 5, max 30 min), `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS` (10s–30min), `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS`, `API_TIMEOUT_MS` (header wait only), `API_FORCE_IDLE_TIMEOUT`. An abort counts as a mid-stream failure: retry, error, keep partial output, or (for subagents) prompt to continue.

### Network access requirements (allowlist, paraphrased)
Core: `api.anthropic.com` (match `/v1/messages` prefix), `claude.ai`, `claude.com`, `platform.claude.com`, `sso.claude.com`, `hcaptcha.com`/`*.hcaptcha.com`, `challenges.cloudflare.com`. Features: `mcp-proxy.anthropic.com`, `downloads.claude.ai`, `storage.googleapis.com`, `registry.npmjs.org`, `bridge.claudeusercontent.com`, `*.frame.claudeusercontent.com`, `github.com`, `api.github.com` (optional), `raw.githubusercontent.com`, `*-review.googlesource.com` (optional), Datadog intake hosts (optional telemetry), `formulae.brew.sh` (Homebrew), `code.claude.com` (docs).

### Cloud provider / gateway routing
Model and auth traffic go to the provider/gateway, but WebFetch preflight still hits `api.anthropic.com` unless `skipWebFetchPreflight: true`; the fast-mode check also goes there via the proxy.

### IP allowlists, GitHub, Desktop
- Route `bridge.claudeusercontent.com` through the same egress as claude.ai; only add proxy egress IPs to the org IP allowlist if dedicated to you.
- GitHub Enterprise Cloud IP restrictions: enable IP allowlist inheritance for Anthropic's app (covers installation requests only). GHES behind firewall: allowlist Anthropic's addresses.
- Desktop/claude.ai need extra CDN hosts (`assets-proxy.anthropic.com`, `*.claudeusercontent.com`) — missing them gives a blank page; `*.claudemcpcontent.com` for widgets.
- Artifacts: Google Fonts optional; JS libraries only from six CDNs (cdnjs, jsdelivr, tailwind, jquery, unpkg, plot.ly). Block with fast rejection.

> ⚠️ **Source inconsistencies flagged:** `storage.googleapis.com` appears twice in the allowlist (plugins and pre-2.1.116 installer). The fetched text has gaps (missing variable names for compression-off and the launcher setting) and run-together names such as "api.anthropic.complatform.claude.com". Verify exact keys on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Startup-read env vars | Shell vars read once at launch | Packing your bag before the trip |
| 2 | `HTTPS_PROXY` | Preferred proxy URL | The gate everyone walks through |
| 3 | `HTTP_PROXY` | Fallback proxy | The backup gate |
| 4 | `NO_PROXY` | Hosts that skip the proxy | VIP list that skips the line |
| 5 | Lowercase precedence | `https_proxy` checked first | The quiet name gets checked first |
| 6 | No SOCKS | SOCKS proxies unsupported | That type of gate doesn't fit |
| 7 | Basic proxy auth | Credentials in proxy URL | Whispering a password at the gate |
| 8 | NTLM/Kerberos | Advanced auth → use a gateway | A fancy lock needs a special doorman |
| 9 | Bundled CA store | Mozilla certs shipped with Claude Code | The trusted-friends list Claude brought |
| 10 | System CA store | OS trust store | Your computer's trusted-friends list |
| 11 | `CLAUDE_CODE_CERT_STORE` | Chooses bundled/system | Which friend lists to use |
| 12 | TLS inspection proxy | Proxy that decrypts traffic | A guard who opens letters |
| 13 | `NODE_EXTRA_CA_CERTS` | Adds custom CA file | Adding a new friend to the list |
| 14 | mTLS | Client also presents a cert | Both sides show ID |
| 15 | `CLAUDE_CODE_CLIENT_CERT/KEY` | Paths to client cert and key | Your ID card and its secret |
| 16 | Rotation reload | Re-read files on settings apply or connection failure | Grabbing your new ID when the old one is rejected |
| 17 | `CLAUDE_CODE_DISABLE_MTLS_RELOAD_ON_STALE_CONNECTION` | Turns off failure re-read | Don't check for a new ID automatically |
| 18 | Half-written rotation | Mismatched pair kept old | Waiting till the new card is fully printed |
| 19 | `claude --debug` | Writes debug log to file | A diary of what Claude loaded |
| 20 | `/status` network rows | Proxy, mTLS, extra CA display | A dashboard of your network setup |
| 21 | Supervisor process | Per-user host for background agents | The house where background helpers live |
| 22 | Env inheritance trap | Supervisor copies first shell's env | It only remembers who opened the door first |
| 23 | Corporate launcher setting | Prefix for background process starts | The required entrance for every helper |
| 24 | `claude daemon stop --any` | Stops supervisor to pick up new config | Waking the house to read new rules |
| 25 | First-byte deadline | Timeout for response headers | How long to wait for someone to pick up |
| 26 | Event-level watchdog | Timeout for parsed events | Waiting for real words, not just breathing |
| 27 | Byte-level watchdog | Timeout for any bytes | Waiting for any sound at all |
| 28 | Body idle timeout | 5-min silence limit for other providers | Hanging up after five quiet minutes |
| 29 | `API_TIMEOUT_MS` | Limits header wait only | How long you'll let it ring |
| 30 | Allowlist | Required hosts for firewalls | The list of places Claude may phone |
| 31 | WebFetch preflight | Domain safety check to api.anthropic.com | Checking a website is safe before visiting |
| 32 | `skipWebFetchPreflight` | Disables that check | Skipping the safety call |
| 33 | IP allowlist inheritance | GitHub feature to trust app IPs | GitHub trusting the app's address book |
| 34 | Fast rejection | Blocking with immediate failure | Saying "no" quickly instead of ignoring |

## Frameworks and mental models

**1. Where to set network variables**

| Context | Put vars in |
|---|---|
| Interactive CLI | Shell, settings.json |
| Sign-in | Shell, `~/.claude/settings.json`, managed |
| Background agents | `~/.claude/settings.json` env / managed |
| Desktop-managed | User or managed settings (not repo) |
| Cloud sessions | Ignored from settings env |

**2. Trust layers**
```
Bundled Mozilla CAs + OS store (default) + NODE_EXTRA_CA_CERTS (extra) + client cert (mTLS)
```

**3. mTLS rotation lifecycle**
```
Replace files → (nothing yet) → connection failure OR settings apply → re-read → retry
                                   HTTP error persists → restart
```

**4. Verify checklist**

| Check | Tool |
|---|---|
| Proxy parsed | `/status` Proxy row |
| mTLS loaded | `/status` rows + debug log |
| CA file loaded | Debug log only |

**5. Watchdog ladder**
```
Request sent → headers? (first-byte / API_TIMEOUT_MS)
            → bytes flowing? (byte-level)
            → events parsing? (event-level)
            → other providers: body idle (5 min)
```

**6. Allowlist buckets**

| Bucket | Examples |
|---|---|
| Must have | api.anthropic.com, claude.ai, platform.claude.com |
| Sign-in | claude.com, sso.claude.com, hcaptcha, cloudflare challenges |
| Features | mcp-proxy, downloads.claude.ai, npm, github.com |
| Optional | api.github.com, Datadog, googlesource review, code.claude.com |

## Short quotes
1. "Claude Code does not support SOCKS proxies." — *Proxy configuration*
2. "settings are the only configuration that reaches every background session on every machine" — *Background agents*
3. "Allowing claude.ai while blocking those hosts produces a blank page rather than an error." — *Desktop and claude.ai*
4. "a blocked library has no fallback" — *Third-party hosts for artifact fonts and libraries*

## Q&A
1. **When are shell network vars read?** Once at startup.
2. **Which proxy var is recommended?** `HTTPS_PROXY`.
3. **NO_PROXY formats?** Space- or comma-separated; `*` for all.
4. **SOCKS supported?** No.
5. **NTLM/Kerberos proxies?** Use an LLM gateway that supports them.
6. **Default trust stores?** Bundled Mozilla plus OS store.
7. **When can't the OS store be read?** npm installs on Node older than 22.15.
8. **How to add a corporate CA?** `NODE_EXTRA_CA_CERTS`.
9. **mTLS variables?** `CLAUDE_CODE_CLIENT_CERT`, `CLAUDE_CODE_CLIENT_KEY`, optional passphrase.
10. **When are rotated certs picked up?** On settings apply or after a connection-level failure (v2.1.232+).
11. **Why restart for telemetry?** OTLP exporters keep the first-loaded cert.
12. **Why can't a repo redirect TLS in Desktop sessions?** Repo settings are ignored for these vars.
13. **How to confirm the CA file loaded?** Debug log; `/status` only shows the path.
14. **Why put vars in settings for background agents?** The shared supervisor inherits only the first shell's env.
15. **What after deploying a launcher setting?** `claude daemon stop --any`.
16. **What does `API_TIMEOUT_MS` limit?** Wait for response headers.
17. **Which watchdogs don't run on Foundry?** Byte-level and first-byte.
18. **Why keep api.anthropic.com reachable with a gateway?** WebFetch preflight and fast-mode check.
19. **Desktop blank page cause?** Blocked CDN hosts like `assets-proxy.anthropic.com`.
20. **How to block artifact CDNs?** With fast rejection, not silent drop.

## Flashcards

| Front | Back |
|---|---|
| Preferred proxy var | `HTTPS_PROXY` |
| Bypass list | `NO_PROXY` |
| SOCKS | Not supported |
| Cert store selector | `CLAUDE_CODE_CERT_STORE` |
| Default cert store | `bundled,system` |
| Node needed for OS store | 22.15+ |
| Custom CA var | `NODE_EXTRA_CA_CERTS` |
| Client cert var | `CLAUDE_CODE_CLIENT_CERT` |
| Key passphrase var | `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE` |
| Disable mTLS failure reload | `CLAUDE_CODE_DISABLE_MTLS_RELOAD_ON_STALE_CONNECTION=1` |
| Debug flag | `claude --debug` |
| Debug log path | `~/.claude/debug/<session-id>.txt` |
| Stop supervisor | `claude daemon stop --any` |
| Event watchdog default | 300 s |
| Direct API byte watchdog | 180 s |
| Body idle default | 5 min |
| Max stream idle | 30 min |
| Bedrock byte opt-in | `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1` |
| Force body idle off | `API_FORCE_IDLE_TIMEOUT=0` |
| Main API host | `api.anthropic.com` |
| Console/OAuth host | `platform.claude.com` |
| Chrome bridge host | `bridge.claudeusercontent.com` |
| Skip WebFetch check | `skipWebFetchPreflight: true` |
| Widget host | `*.claudemcpcontent.com` |
| Homebrew update host | `formulae.brew.sh` |
