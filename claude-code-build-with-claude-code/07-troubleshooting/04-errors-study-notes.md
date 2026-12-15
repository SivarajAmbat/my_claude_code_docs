# Error reference — Study Notes

> **Source:** [Error reference – Claude Code Docs](https://code.claude.com/docs/en/errors)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Coverage flag:** The source page is longer than 100,000 characters, and the fetch stopped partway through the auto mode section. These notes cover the lookup index, automatic retries, retry tuning, server errors and the first part of auto mode. Later sections (usage limits, authentication, network, request, command-line, tool, plugin and configuration errors in detail) are only known from the index.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Scope
This page is a lookup reference for runtime errors that Claude Code itself shows. It also says what to check when answers look worse than usual but no error appears. Install-time errors printed by the launching shell are on a different page. The same errors and fixes apply to the CLI, the IDE extensions and the desktop app, because all of them wrap the same CLI.

### Find your error (index)
The page opens with a very large table that maps each message to a section. The main groups are:
- **Server errors:** 500, repeated 529, high load, timeouts, no response, mid-response failures, auto mode classifier failures
- **Usage limits:** session, weekly and per-model limits, 429s, low credits, spend limits
- **Authentication:** login, OAuth refresh, API keys, `apiKeyHelper`, cloud-provider credentials, MCP re-auth, Remote Control sign-in
- **Network:** connection refused, proxies, SSL/CA certificates, 403 blocks, cloud-session hosts
- **Request errors:** prompt or context too long, images and PDFs, invalid tool schemas, model IDs, thinking/effort settings, orphaned tool results, safety flags
- **Command-line, tool, plugin, background-session, wrapper/IDE and configuration warnings**

### Automatic retries
Transient failures are retried up to **10 times with exponential backoff** before you see anything. So by the time an error shows, the retries have already happened. Things it retries:
- 5xx, 529 and timeouts that arrive before any output
- A server error after thinking but before text or a tool call (up to 2×)
- Dropped connections, including ones caused by the computer sleeping
- Stalled streams (re-streamed at most once)
- A missing first byte (no headers before the deadline)
- A content-filter stop before output (re-sent once)
- Temporary 429 throttles. Spend-limit 429s are not retried.
- Context overflow: the request is re-sent with a smaller `max_tokens`, or the conversation is compacted
- A tool call announced but missing (up to 2×)
- Stale AWS/GCP credentials, and a 401/403 when `apiKeyHelper` is in use (the script is run again)

Things it does **not** retry:
- TLS certificate validation failures. These show on the first attempt.
- Failures after Claude has completed a block of text or a tool call. Retrying could run tools twice, so Claude Code keeps the partial work.
- Failures after the response has finished
- A Bedrock response with the wrong content-type
- Denials from your organization's policy (Inference hooks)

### What you see while retrying
A `Retrying in Ns · attempt x/y` countdown. The specific reason shows right away for problems you can act on (network down, TLS, rate limit). For other errors it appears from the third attempt. For a 529, the line also names where to check service status. A **Waiting for API response** banner appears after 20 s without data. On gateway-style connections (`ANTHROPIC_BASE_URL`, apps gateway, `ANTHROPIC_AWS_BASE_URL`) it appears after 45 s (v2.1.309+). The banner is a warning, not a failure.

### Tune retry behavior (environment variables)
- `CLAUDE_CODE_MAX_RETRIES`: default 10, max 15
- `CLAUDE_CODE_RETRY_WATCHDOG=1`: keeps retrying 429/529 errors in unattended or CI runs. Related variables cap the total wait, the wait for a usage-limit reset, the recheck interval and the wait for subagent per-model limits.
- `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` / `_MAX_DELAY_MS`: the backoff window for 529s
- `API_TIMEOUT_MS`: default 600000. This is the time allowed to receive response headers, not a cap on the whole stream.
- `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES`, `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS`

Even with the watchdog on, retries stop for spend limits, used-up credits and responses carrying `x-should-retry: false`. A non-streaming attempt ends at its request timeout (300 s locally by default) or after about 5–6 minutes of body idle time, whichever comes first.

### Server errors
- **500 / 5xx:** a failure on the provider side, not caused by your prompt. Check status.claude.com (or the provider's status page), wait, then type "try again". If every request fails behind a gateway, check that the gateway accepts the tool-search fields. If the error persists with no posted incident, use `/feedback`.
- **Repeated 529:** the API is at capacity for everyone. This is not your quota. Wait, or use `/model` to switch models, since capacity is tracked per model.
- **Request timed out:** the 10-minute default. Check for an `API_TIMEOUT_MS=0` bug on older versions, raise the timeout for slow proxies, and follow any variable the message names.
- **No response from API:** no headers arrived before the first-byte deadline. The first attempt and the retry use different deadlines, and about one second is added per 32 KB of request body. Raise `API_TIMEOUT_MS` or `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS` if a proxy holds responses until they finish.
- **"The response above may be incomplete":** a failure in the middle of a stream after some output was complete. Variants name the cause: server error, connection lost, sleep, stopped arriving, part never arrived, malformed. In an interactive session, reply `continue`. Non-interactive runs and subagents may continue automatically first.

### Auto mode classifier failures (partial)
Auto mode can't approve an action when its classifier fails. Possible reasons: the model is unavailable or rate-limited, the response couldn't be parsed, a separate safety filter was triggered by earlier conversation content (retrying won't help, so start fresh or switch permission mode), the transcript is too long for the classifier (falls back to a manual prompt, so use `/compact`), or there was no server verdict 10 times in a row (Claude stops). On Bedrock, check the IAM permissions for the classifier model. Check `CLAUDE_CODE_AUTO_MODE_MODEL` if you set it.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Runtime error | An error Claude Code shows while running, not during install | A hiccup while playing, not while unboxing |
| 2 | Error index table | A lookup from the message text to the right section | The index at the back of a book |
| 3 | Automatic retries | Up to 10 silent re-tries with backoff | Knocking again before giving up |
| 4 | Exponential backoff | Waits that grow longer between retries | Waiting a bit longer each time |
| 5 | Mid-response failure | Breakage after some output was completed | The phone call dropping halfway |
| 6 | No double execution | Doesn't re-run requests whose tool calls finished | Don't pour the milk twice |
| 7 | 500 / 5xx | An unexpected failure on the provider side | The kitchen had a problem, not your order |
| 8 | 529 Overloaded | The API is at capacity for all users | The restaurant is full |
| 9 | Per-model capacity | Switching models can avoid overload | Try the other restaurant next door |
| 10 | 529 ≠ quota | Overload doesn't count against your usage | A full restaurant doesn't charge you |
| 11 | 429 throttle | Temporary rate limiting | "Slow down a moment" |
| 12 | Spend-limit 429 | A budget cap. Not a throttle, so it isn't retried | Your allowance ran out |
| 13 | Request timed out | No response before the deadline (10 min default) | Waited too long at the door |
| 14 | No response from API | No headers before the first-byte deadline | Nobody even said hello |
| 15 | First-byte deadline | Time allowed for the first response bytes | How long you wait for "hi" |
| 16 | `API_TIMEOUT_MS` | Time allowed per attempt for headers | The waiting-room timer |
| 17 | Stalled stream | Connection open but no data flowing | A tap that stopped dripping |
| 18 | Streaming idle watchdog | Aborts streams that go silent | A guard who hangs up on silence |
| 19 | Waiting for API response banner | A warning after 20 s (45 s on gateways) of silence | "Still waiting…" sign |
| 20 | Retry countdown | `Retrying in Ns · attempt x/y` | A countdown before knocking again |
| 21 | "Response above may be incomplete" | Partial output kept after a mid-stream failure | Half a drawing saved instead of thrown away |
| 22 | `continue` | Reply to resume a cut-off turn | "Please finish what you were saying" |
| 23 | Non-streaming fallback | Re-sends without streaming when stream events break | Mailing a letter instead of a phone call |
| 24 | TLS certificate failure | Not retried, so it surfaces immediately | A wrong key won't work no matter how often you try |
| 25 | `NODE_EXTRA_CA_CERTS` | An extra CA bundle, e.g. for an inspecting proxy | Telling Claude which ID badges to trust |
| 26 | `CLAUDE_CODE_MAX_RETRIES` | Retry count (default 10, max 15) | How many knocks |
| 27 | `CLAUDE_CODE_RETRY_WATCHDOG` | Keeps retrying capacity errors in CI | A patient robot that keeps knocking |
| 28 | `x-should-retry: false` | A header that stops retries | A "don't knock again" sign |
| 29 | Overload backoff vars | Base/max delays for 529 retries | How long to wait between knocks when it's busy |
| 30 | Context-overflow retry | Shrinks `max_tokens` or compacts | Packing a smaller bag to fit |
| 31 | `apiKeyHelper` | A script that supplies the API key, re-run on 401/403 | A helper who fetches a fresh key |
| 32 | Inference hooks | Enterprise policy checks on requests. Denials aren't retried | The school principal saying no |
| 33 | Auto mode classifier | A model that judges whether an action is safe to auto-approve | A safety checker at the gate |
| 34 | Classifier transcript overflow | Conversation too long, so a manual prompt is used | The checker can't read a book that long |
| 35 | Safety-filter block | Earlier content trips the filter. Retrying won't help | A banned word earlier in the chat |
| 36 | `/feedback` | Report persistent errors to Anthropic | Telling the grown-ups |
| 37 | status.claude.com | Service health page | The "is it broken for everyone?" board |

## Frameworks and mental models

**1. Where in the response did it fail?**
```
Before any output ............ retried (up to budget)
After thinking, before text/tool  retried a few times (≈2)
After a text block / tool call  NOT re-run → keep partial, "may be incomplete"
After the response finished ..... kept, turn ends normally
```

**2. Retry vs no retry**

| Retried | Not retried |
|---|---|
| 5xx / 529 / timeouts (early) | TLS certificate failures |
| Dropped connections, sleep | Failures after a completed block |
| Stalls, missing first byte | Bedrock wrong content-type |
| Temporary 429 | Spend-limit 429, org policy denial |
| Stale cloud creds, apiKeyHelper 401/403 | `x-should-retry: false` |

**3. Server-error playbook:** check status page → wait → "try again" → switch `/model` (for 529) → check the gateway config → `/feedback`.

**4. Timeout knobs**

| Symptom | Knob |
|---|---|
| Slow proxy, headers arrive late | `API_TIMEOUT_MS` |
| First attempt times out, retry works | `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS` |
| Fail fast in scripts | Lower `CLAUDE_CODE_MAX_RETRIES` |
| CI should outlast busy periods | `CLAUDE_CODE_RETRY_WATCHDOG=1` |
| Non-streaming re-sends waste time | `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES=0` |

**5. Auto mode failure decoder**

| Cause | Do |
|---|---|
| Classifier model unavailable | Wait and retry. Check Bedrock IAM / `CLAUDE_CODE_AUTO_MODE_MODEL` |
| Unparseable verdict | Retry, or run `claude --debug` |
| Safety filter on earlier content | Change permission mode or start a fresh chat |
| Transcript too long | Approve manually, then `/compact` |
| No verdict ×10 | Send again, check the gateway, or leave auto mode |

**6. Error groups map:** Server · Usage limits · Authentication · Network · Request · Command-line · Tool · Plugin · Background session · Wrapper/IDE · Configuration warnings · Response quality.

## Short quotes
1. "retries transient failures up to 10 times with exponential backoff before showing you an error" — *Automatic retries*
2. "A 529 is not your usage limit and doesn't count against your quota." — *Repeated 529*
3. "Re-sending the request could run the same tool calls twice" — *The response above may be incomplete*
4. "Retrying will not help; the same conversation content will trigger the filter again" — *Auto mode*

## Q&A
1. **Which errors does this page cover?** Runtime errors that Claude Code shows. Install errors are covered elsewhere.
2. **Do these errors differ between the CLI, IDE and desktop?** No. All of them wrap the same CLI.
3. **How many silent retries happen by default?** Up to 10, with exponential backoff.
4. **Why isn't a mid-stream failure re-run?** Doing so could run completed tool calls twice.
5. **What do you do with "The response above may be incomplete"?** Reply `continue` in an interactive session.
6. **Is a 529 counted against your quota?** No. It means the API is at capacity for everyone.
7. **Quick workaround for repeated 529s?** Switch models with `/model`.
8. **What is the default request timeout?** 10 minutes (`API_TIMEOUT_MS`=600000).
9. **What does "No response from API" mean?** No response headers arrived before the first-byte deadline.
10. **Are TLS certificate errors retried?** No. They show at once so you can fix them.
11. **When does the Waiting for API response banner appear?** After 20 s without data, or 45 s on gateway connections.
12. **How do you keep CI runs alive through capacity errors?** Set `CLAUDE_CODE_RETRY_WATCHDOG=1`.
13. **What stops the watchdog from retrying?** Spend limits, used-up credits and `x-should-retry: false`.
14. **What happens on a 401 when `apiKeyHelper` is used?** The script runs again and the request is retried.
15. **Why does an org-policy denial not retry?** The denial is about the request's content, not the model.
16. **The auto mode classifier transcript is too long. What happens?** It falls back to a manual permission prompt. Run `/compact`.
17. **A 500 with no posted incident persists. What should you do?** Run `/feedback`.
18. **How do you avoid re-pasting a long prompt after an error?** Type "try again". The original message is still in the conversation.

## Flashcards

| Front | Back |
|---|---|
| Default retry count | 10 (max 15) |
| Retry count variable | `CLAUDE_CODE_MAX_RETRIES` |
| Keep retrying in CI | `CLAUDE_CODE_RETRY_WATCHDOG=1` |
| Per-attempt header timeout | `API_TIMEOUT_MS` (600000) |
| First-byte deadline variable | `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS` |
| 529 means | API at capacity, not your quota |
| 529 workaround | `/model` to switch |
| 5xx means | A provider-side failure |
| Status page | status.claude.com |
| Waiting banner threshold | 20 s (45 s via gateway) |
| Mid-stream partial notice | "The response above may be incomplete" |
| Resume a cut-off turn | Reply `continue` |
| Not retried: certificates | TLS validation failures |
| Stop-retry header | `x-should-retry: false` |
| 529 backoff start | `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` (500) |
| 529 backoff ceiling | `..._MAX_DELAY_MS` (32000) |
| Non-streaming local timeout | 300 s |
| Classifier too long → | Manual prompt, then `/compact` |
| Safety-filter block → | Fresh chat or change permission mode |
| Debug auto mode | `claude --debug` |
| Report persistent errors | `/feedback` |
| Auto mode model override | `CLAUDE_CODE_AUTO_MODE_MODEL` |

> **Flags:** (1) The fetched text was truncated at 100k characters (see the Coverage flag). (2) In the fetched text, several sentences have missing links or words. For example, the request-timeout and "No response" paragraphs have gaps where variable names should be. Confirm those details on the live page. (3) The retry list says up to 10 retries, but the watchdog default for transient errors is 300. That is consistent only because the watchdog removes the cap.
