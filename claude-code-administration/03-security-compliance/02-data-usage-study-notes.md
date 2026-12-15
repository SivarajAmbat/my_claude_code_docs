# Data usage — Study Notes

> **Source:** [Data usage – Claude Code Docs](https://code.claude.com/docs/en/data-usage)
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

### Data training policy
- **Consumer (Free, Pro, Max, Ultra):** you choose whether your data helps train future models; if the setting is on, Claude Code usage from those accounts is included.
- **Commercial (Team, Enterprise, API, third-party platforms, Claude Gov):** no training on Claude Code code or prompts unless the customer opts in (e.g. Development Partner Program).

### Development Partner Program
An org admin can explicitly opt the organization in to share training material. Only for Anthropic's first-party API — not Bedrock or Google Cloud's Agent Platform.

### `/feedback`
Feedback may be used to improve products. Transcripts sent via `/feedback` or `/share` are kept **5 years**. Claude can also draft a report locally for you to review; nothing goes out until you send it.

### Session quality surveys
The "How is Claude doing this session?" rating (even Dismiss) records only the rating — no transcript. An optional follow-up asks to share the transcript:
- **Yes:** uploads conversation, subagent transcripts and raw session log; known API key/token patterns redacted, but code and file contents go as-is; kept up to **6 months**. On Bedrock, Agent Platform, Foundry and gateway sessions, it writes a local bundle in `~/.claude/feedback-bundles/` instead.
- **No:** nothing sent. **Don't ask again:** suppresses future follow-ups.
Survey data doesn't affect training preferences and can't be used for training. Disable with `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` (also off with `DISABLE_TELEMETRY`, `DO_NOT_TRACK`, or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`). `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL=1` re-enables ratings to your own OpenTelemetry collector only.

### Data retention
- **Consumer:** 5 years if training is allowed; 30 days if not. Change at `claude.ai/settings/data-privacy-controls`.
- **Commercial:** 30 days standard. **Zero data retention (ZDR)** for qualified Claude for Enterprise accounts — not part of the standard plan, enabled per org by the account team.
- **Local cache:** transcripts stored in plaintext under `~/.claude/projects/` for 30 days (tune with `cleanupPeriodDays`); Desktop/Cowork transcripts are exempt by default.
- Cloud sessions can be deleted anytime, permanently removing event data.

### Data access
Remote Control sessions follow the local data flow, with the transcript synced via Anthropic servers while connected. Remote (cloud) Claude Code only accesses the repo you started the session in, not every connected repo.

### Local data flow
Claude Code runs locally and sends prompts and outputs over TLS 1.2+. Works with most VPNs and LLM proxies. Encryption at rest by provider (paraphrased):
- Anthropic API — AES-256 disk encryption; ZDR for no persistence.
- Bedrock — AES-256 with AWS-managed keys; customer keys via KMS.
- Google Cloud's Agent Platform — Google-managed keys; CMEK available.
- Microsoft Foundry — depends on hosting option (Azure vs Anthropic-hosted).

### Cloud execution data flow
Repo cloned into an isolated VM; transcript stored so you can return; GitHub credentials stay server-side behind a proxy; all outbound traffic passes a security proxy for audit/abuse prevention; same data policies as local use. Self-hosted runners keep execution on your infrastructure.

### Telemetry services
- **Metrics** (latency, reliability, usage; never code, prompts or file paths) → opt out with `DISABLE_TELEMETRY=1`.
- **Error reports** (internal stack traces; secrets, paths, emails redacted) → opt out with `DISABLE_ERROR_REPORTING=1`. On only for Pro/Max/Ultra sign-ins, v2.1.198+, direct Claude API, and no ZDR/HIPAA agreement.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` turns off all non-essential traffic. It and `DISABLE_TELEMETRY` also disable feature-flag evaluation (some features may become unavailable); `DISABLE_ERROR_REPORTING` doesn't.
- `/feedback` sends conversation history including code; you pick scope (current session default, or same-project sessions from last 24h / 7 days). Stored in Google Cloud Storage; optional public GitHub issue. Opt out with `DISABLE_FEEDBACK_COMMAND`. Third-party providers or no Anthropic credentials → local bundle in `~/.claude/feedback-bundles/`.

### Defaults by API provider
Bedrock, Agent Platform, Foundry and Claude Platform on AWS: metrics, error reports and `/feedback` default **off**. Surveys and the WebFetch domain check run everywhere. Gateway sessions disable analytics/errors/survey ratings with no re-enable. `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` turns metrics on by default for third-party providers (still opt-out-able). The WebFetch check has its own opt-out (`skipWebFetchPreflight`), as does marketplace auto-install (`CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL`). All env vars can live in `settings.json`.

### WebFetch domain safety check
Before fetching, only the **hostname** goes to `api.anthropic.com` for a blocklist check. Passing hosts cached 5 minutes; blocked/failed hosts rechecked next time. Not affected by the non-essential-traffic switch. If `api.anthropic.com` is blocked, WebFetch fails unless allowlisted or `skipWebFetchPreflight: true` is set — then pair with domain restrictions.

### Source inconsistencies flagged
- Retention differs by path: `/feedback`/`/share` transcripts 5 years vs survey-shared transcripts up to 6 months — easy to confuse.
- The provider table says third-party metrics are "default off" yet pairs that with "`CLAUDE_CODE_USE_…` must be 1" — that reads like a condition for using the provider, not for enabling metrics. Ambiguous wording.
- Several link labels and run-together env names (e.g. `DISABLE_TELEMETRYDO_NOT_TRACK…`) were garbled in the fetch; the `DISABLE_FEEDBACK_COMMAND` value was missing (presumably `1`).

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Consumer plans | Free, Pro, Max, Ultra | Home users |
| 2 | Commercial plans | Team, Enterprise, API, 3rd-party, Gov | Business users |
| 3 | Training opt-in (consumer) | User setting allowing model training | Letting the teacher learn from your homework |
| 4 | Commercial no-training default | No training without opt-in | Business homework stays private |
| 5 | Development Partner Program | Org opt-in to share training data | Volunteering your homework on purpose |
| 6 | `/feedback` | Sends a report with conversation history | Mailing a letter to the makers |
| 7 | `/share` | Same submission path as `/feedback` | Another mailbox, same post office |
| 8 | 5-year feedback retention | How long feedback transcripts are kept | The letter is kept for 5 years |
| 9 | Session quality survey | Rating only, no transcript | A smiley-face card |
| 10 | Transcript-share follow-up | Optional upload of session logs | "Can we read your diary to improve?" |
| 11 | Secret redaction | Known key/token patterns removed | Blacking out passwords |
| 12 | Feedback bundle | Local archive in `~/.claude/feedback-bundles/` | A sealed envelope you mail yourself |
| 13 | `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY` | Turns off surveys | No more smiley cards |
| 14 | OTel survey opt-in | Ratings only to your own collector | Smiley cards go to your own box |
| 15 | Consumer retention | 5 years (training on) / 30 days (off) | How long the drawer keeps things |
| 16 | Commercial retention | 30 days standard | Business drawer empties monthly |
| 17 | Zero data retention (ZDR) | No server-side persistence, per-org approval | Nothing stays in the drawer |
| 18 | Local transcript cache | Plaintext in `~/.claude/projects/` | Your own diary on your computer |
| 19 | `cleanupPeriodDays` | Sets local cache lifetime | When to throw out old diaries |
| 20 | Cloud session deletion | Permanently removes event data | Shredding the paper |
| 21 | Repo-scoped access | Cloud session sees only its own repo | Only opening the toy box you picked |
| 22 | TLS 1.2+ | Encryption in transit | A locked mail truck |
| 23 | Encryption at rest | Provider-dependent storage encryption | A locked safe at the warehouse |
| 24 | CMEK / KMS | Customer-managed keys | You hold the safe key |
| 25 | Security proxy | Logs outbound cloud traffic | A guard at the gate writing names |
| 26 | Metrics telemetry | Latency/usage data, no code | Counting how fast you ran, not what you said |
| 27 | Error reports | Redacted internal stack traces | Telling the mechanic what broke |
| 28 | `DISABLE_TELEMETRY` | Opt out of metrics | Stop counting |
| 29 | `DISABLE_ERROR_REPORTING` | Opt out of error reports | Stop calling the mechanic |
| 30 | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Disable all non-essential traffic | Quiet mode for everything extra |
| 31 | Feature-flag evaluation | Lost when telemetry/nonessential off | Some surprise features stay hidden |
| 32 | `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` | Turns metrics on for third-party providers | The host says counting is OK |
| 33 | WebFetch domain check | Hostname-only blocklist lookup | Asking "is this street safe?" before visiting |
| 34 | `skipWebFetchPreflight` | Disables the domain check | Skipping the safety question |

## Frameworks and mental models

**1. Training decision tree**
```
Plan?
 ├─ Consumer ─> setting on? ─ yes ─> may train (5-yr retention)
 │                          └ no  ─> no train (30-day)
 └─ Commercial ─> opted in (e.g. DPP)? ─ yes ─> may train
                                       └ no  ─> no train (30-day / ZDR)
```

**2. Retention cheat table**

| Data | Retention |
|---|---|
| Consumer, training on | 5 years |
| Consumer, training off | 30 days |
| Commercial standard | 30 days |
| Commercial ZDR | None server-side |
| `/feedback`, `/share` | 5 years |
| Survey transcript share | Up to 6 months |
| Local cache | 30 days (configurable) |

**3. Telemetry kill switches**

| Switch | Turns off |
|---|---|
| `DISABLE_TELEMETRY` | Metrics (+ flags, surveys) |
| `DISABLE_ERROR_REPORTING` | Error reports |
| `DISABLE_FEEDBACK_COMMAND` | `/feedback` |
| `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY` | Surveys |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | All of the above |
| `skipWebFetchPreflight` | WebFetch domain check (separate) |

**4. Provider defaults**

| Service | Claude API | Bedrock / Agent Platform / Foundry / Claude Platform on AWS |
|---|---|---|
| Metrics | On | Off |
| Error reports | On (conditions) | Off |
| `/feedback` | On | Off (local bundle) |
| Surveys | On | On |
| WebFetch check | On | On |

**5. Data path: local vs cloud**
```
Local:  you ─TLS─> provider (encrypted at rest per provider); transcript cache on disk
Cloud:  repo ─> isolated VM ─> security proxy ─> internet; GitHub creds via proxy
```

## Short quotes
1. "Metrics never include your code, prompts, or file paths." — *Telemetry services*
2. "Nothing is uploaded unless you explicitly select Yes." — *Session quality surveys*
3. "Only the hostname is sent, not the full URL, path, or page contents." — *WebFetch domain safety check*
4. "ZDR is not included in the standard Enterprise plan" — *Data retention*
5. "Claude does not access repositories that you have connected but have not started a session in." — *Data access*

## Q&A
1. **Does Anthropic train on commercial Claude Code prompts?** No, unless the customer opts in.
2. **Who can join the Development Partner Program?** An org admin, on the first-party API only.
3. **How long are `/feedback` transcripts kept?** 5 years.
4. **Does a survey rating send the transcript?** No — only the rating.
5. **How long are survey-shared transcripts kept?** Up to 6 months.
6. **What happens on Bedrock when you share?** A local bundle is written to `~/.claude/feedback-bundles/`.
7. **Consumer retention with training off?** 30 days.
8. **How do you get ZDR?** Qualified Enterprise accounts, enabled per org by the account team.
9. **Where are local transcripts stored?** `~/.claude/projects/`, plaintext, 30 days by default.
10. **Which setting changes that?** `cleanupPeriodDays`.
11. **What encryption in transit is used?** TLS 1.2+.
12. **What do metrics exclude?** Code, prompts, file paths.
13. **When are error reports on?** Pro/Max/Ultra sign-in, v2.1.198+, direct Claude API, no ZDR/HIPAA.
14. **Side effect of `DISABLE_TELEMETRY`?** Disables feature-flag evaluation.
15. **Does the non-essential traffic switch stop the WebFetch check?** No; use `skipWebFetchPreflight`.
16. **What's sent for the WebFetch check?** Only the hostname, to `api.anthropic.com`.
17. **How long is a passing hostname cached?** Five minutes.

## Flashcards

| Front | Back |
|---|---|
| Consumer plans | Free, Pro, Max, Ultra |
| Commercial training default | No training |
| DPP availability | First-party API only |
| `/feedback` retention | 5 years |
| Survey transcript retention | Up to 6 months |
| Consumer retention, training on | 5 years |
| Consumer/commercial standard | 30 days |
| Privacy settings URL | `claude.ai/settings/data-privacy-controls` |
| No server persistence | ZDR |
| Local transcript folder | `~/.claude/projects/` |
| Local cache setting | `cleanupPeriodDays` |
| Local feedback bundle | `~/.claude/feedback-bundles/` |
| Transit encryption | TLS 1.2+ |
| Bedrock customer keys | AWS KMS |
| Metrics opt-out | `DISABLE_TELEMETRY=1` |
| Error report opt-out | `DISABLE_ERROR_REPORTING=1` |
| Feedback opt-out | `DISABLE_FEEDBACK_COMMAND` |
| Survey opt-out | `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` |
| Everything extra off | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` |
| Survey to own OTel | `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL=1` |
| WebFetch check opt-out | `skipWebFetchPreflight: true` |
| WebFetch check host | `api.anthropic.com` |
| Passing host cache | 5 minutes |
| Third-party metrics on via | `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` |
| `/feedback` storage | Google Cloud Storage |
