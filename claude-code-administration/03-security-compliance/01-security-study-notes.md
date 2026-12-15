# Security — Study Notes

> **Source:** [Security – Claude Code Docs](https://code.claude.com/docs/en/security)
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

### How security is approached
- **Foundation:** built under Anthropic's security program; certifications (SOC 2 Type 2, ISO 27001) are in the Trust Center.
- **Permission-based architecture:** the permission mode decides what Claude can do without asking.
  - **Auto mode** (default starting mode for interactive terminal and VS Code): a separate classifier model reviews actions and blocks unsafe ones. Your ask/deny rules still apply; orgs can disable auto mode.
  - **Manual mode:** starts read-only; asks before edits, tests or commands (approve once or always). Built-in read-only commands like `ls`, `cat`, `git status` run without asking.
- **Built-in protections:**
  - Sandboxed Bash (configure via `/sandbox`).
  - Working-directory boundary: in Manual mode, file tools ask before going outside the launch folder. It's only a prompt — an approved Bash command can still write anywhere your account can. Add folders as additional directories, or use sandboxing for OS-level limits.
  - Prompt-fatigue mitigation: allowlists per user, codebase or org.
  - Accept Edits mode: auto-approves edits plus a fixed set of file commands (`mkdir`, `touch`, `rm`, `mv`, `cp`, `sed`) inside the working directory.
- **User responsibility:** you must review code and commands before approving.

### Prompt injection defenses
Prompt injection = malicious text trying to hijack the assistant's instructions.
- **Core:** Manual-mode approvals for sensitive operations; network commands like `curl`/`wget` prompt by default (allow with `Bash(curl *)`, block via `permissions.deny`). Deny rules match command text only — use sandbox network isolation for text-independent enforcement.
- **Privacy:** limited retention, restricted access to session data, user control over training preferences.
- **Additional:** network tools need approval in Manual mode; WebFetch usually passes the page through a separate model call so Claude sees a summary, not raw content; workspace trust dialog for untrusted folders (project MCP servers have their own prompt); `-p` sessions show neither prompt; launching in your home directory never persists trust (start in a project subfolder); commands Claude can't fully analyze always prompt in Manual mode, even with partial allow rules like `Bash(git *)`; unmatched commands fail closed; credentials go to macOS Keychain, a `0600` file on Linux, or a profile-protected file on Windows.
- **Windows WebDAV:** avoid enabling it or letting Claude touch `\\*` paths — it can trigger remote network requests that sidestep permissions.
- **Untrusted content best practices:** review commands, don't pipe untrusted content straight in, verify critical file changes, use VMs for scripts/external services, report oddities with `/feedback`.

### MCP security
Project servers live in `.mcp.json` (can be committed), but user-level servers and plugins add more, so reviewing that file isn't the full picture. Prefer your own servers or trusted providers. Anthropic reviews directory connectors against its policy but doesn't security-audit or manage any MCP server.

### Cloud execution security
Default cloud sessions run in an isolated Anthropic-managed VM. Self-hosted runners shift isolation/egress/credential responsibility to you. In Anthropic-hosted environments: limited/configurable network; GitHub credentials stay encrypted server-side, with a short-lived scoped credential in the VM and a proxy attaching the real one; the proxy blocks branch deletions and non-branch pushes (e.g. tags), and branch protection is enforced per your connected access; operations audit-logged; idle VMs reclaimed; sessions deletable. Remote Control is different: execution stays local, traffic goes over TLS via the Anthropic API, transcripts sync through Anthropic servers while connected, and multiple short-lived scoped credentials limit blast radius.

### Best practices
- **Sensitive code:** review changes, project-specific permissions, run the whole process in a sandbox runtime or dev container, audit with `/permissions`.
- **Teams:** managed settings, version-controlled permission configs, training, OpenTelemetry monitoring, `ConfigChange` hooks to audit/block settings edits.
- **Reporting vulnerabilities:** don't disclose publicly, report via HackerOne, include reproduction steps, allow time to fix.

### Related resources
Security guidance plugin, `/security-review`, sandbox environments, permissions, monitoring, dev containers, Trust Center, CISO's guide.

### Source inconsistencies flagged
- Several link labels were blank in the fetch (e.g. the IDE security sentence starts mid-thought; the cloud section begins with a dangling comma; the Remote Control product name is missing before "sessions work differently").
- Privacy policy names for consumer vs commercial terms were missing from the text.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Security program | Anthropic's overarching security practices | The castle's rulebook |
| 2 | Trust Center | Hub for SOC 2 / ISO 27001 docs | The trophy cabinet of safety badges |
| 3 | Permission mode | Sets what Claude does without asking | How much you trust the helper today |
| 4 | Auto mode | Classifier model approves/blocks actions | A robot hall monitor |
| 5 | Classifier | Separate model judging action safety | A second pair of eyes |
| 6 | Manual mode | Read-only start; asks before changes | Asking permission every time |
| 7 | Read-only commands | `ls`, `cat`, `git status` run freely | Looking is always OK |
| 8 | Sandboxed Bash | OS isolation for shell commands | Commands in a playpen |
| 9 | Working-directory boundary | Prompt before file tools leave launch folder | "Stay in your room unless you ask" |
| 10 | Additional directory | Extra folder pre-approved for access | Adding a second room you can enter |
| 11 | Allowlist | Pre-approved safe commands | A list of always-OK chores |
| 12 | Accept Edits mode | Auto-approves edits + basic file commands in cwd | Free to tidy your own room |
| 13 | User responsibility | You review before approving | You're still the grown-up |
| 14 | Prompt injection | Malicious text that hijacks instructions | A sneaky note saying "do bad stuff" |
| 15 | Network command approval | `curl`/`wget` prompt by default | Ask before calling outside |
| 16 | Deny rule | Blocks commands matching text | A "never do this" list |
| 17 | WebFetch summaries | Separate model reads raw page | A friend reads the letter and tells you the gist |
| 18 | Workspace trust dialog | Prompt for untrusted folders | "Do you trust this house?" |
| 19 | Home-directory trust | Not persisted; prompts each launch | Never fully moving into the hallway |
| 20 | Unanalyzable command prompt | Complex commands always ask | "I don't understand this, may I?" |
| 21 | Fail-closed matching | Unmatched commands need approval | Unknown = ask first |
| 22 | Credential storage | Keychain / 0600 file / profile ACL | A locked safe for keys |
| 23 | WebDAV risk | Windows feature that can bypass permissions | A secret door to the internet |
| 24 | `/feedback` | Report suspicious behavior | Telling the teacher |
| 25 | `.mcp.json` | Project MCP server config | The list of borrowed toys for this project |
| 26 | MCP audit stance | Anthropic doesn't audit MCP servers | Check strangers' toys yourself |
| 27 | Cloud session VM | Isolated Anthropic-managed machine | A separate playroom far away |
| 28 | GitHub proxy | Attaches real credentials server-side | A butler who holds the house key |
| 29 | Push restrictions | No branch deletes or tag pushes | Can add pages, can't rip out chapters |
| 30 | Audit logging | All cloud operations logged | A diary of everything done |
| 31 | Remote Control | Web UI driving a local process | A remote for the TV at home |
| 32 | Blast radius | Damage from one compromised credential | How far a spill spreads |
| 33 | `ConfigChange` hooks | Audit/block in-session settings changes | An alarm on the rulebook |
| 34 | HackerOne | Vulnerability reporting channel | The secret mailbox for bugs |

## Frameworks and mental models

**1. Permission modes at a glance**

| Mode | Who decides | Default for |
|---|---|---|
| Auto | Classifier + your rules | Interactive terminal, VS Code |
| Manual | You | Opt-in |
| Accept Edits | Auto for edits in cwd | Opt-in |

**2. Defense in depth**
```
Permissions (prompt/rules)
  └─ Sandbox (OS limits on Bash)
      └─ Container / VM (whole process)
          └─ Managed settings (org policy)
```

**3. Prompt-injection checklist**
```
Review → Don't pipe untrusted → Verify critical files → VM for risky → /feedback
```

**4. Boundary types**

| Control | Strength |
|---|---|
| Working-dir boundary | Prompt only |
| Deny rule | Text match only |
| Sandbox | OS-enforced for Bash |
| VM / container | Isolates whole process |

**5. Cloud vs Remote Control**

| Aspect | Cloud session | Remote Control |
|---|---|---|
| Execution | Anthropic VM | Your machine |
| Credentials | Proxy-held GitHub creds | Short-lived scoped creds |
| Sandbox/VM | Yes | None |

**6. Responsible disclosure**
```
Find bug → keep quiet → HackerOne → repro steps → wait for fix
```

## Short quotes
1. "You're responsible for reviewing proposed code and commands for safety before approval." — *User responsibility*
2. "no system is completely immune to all attacks." — *Protect against prompt injection*
3. "A deny rule matches the command as written" — *Core protections*
4. "does not security-audit or manage any MCP server." — *MCP security*
5. "The boundary is a permission prompt" — *Built-in protections*

## Q&A
1. **Default starting mode for interactive terminal?** Auto mode.
2. **How does auto mode decide?** A separate classifier model reviews actions.
3. **Do deny rules apply in auto mode?** Yes, ask and deny rules still apply.
4. **What runs without asking in Manual mode?** Built-in read-only commands like `ls`, `cat`, `git status`.
5. **Is the working-directory boundary OS-enforced?** No, it's a prompt; use sandboxing for OS limits.
6. **What does Accept Edits auto-approve?** Edits plus `mkdir`, `touch`, `rm`, `mv`, `cp`, `sed` in cwd.
7. **How do you stop `curl` entirely?** Add it to `permissions.deny` (or use sandbox network isolation).
8. **Why does WebFetch reduce injection risk?** Claude gets a summary from a separate model, not the raw page.
9. **Why does trust reprompt in the home directory?** It's held per session only; start in a project subfolder.
10. **Do `-p` sessions show trust prompts?** No.
11. **Where are credentials stored on Linux?** A file with mode `0600`.
12. **What Windows feature should be avoided?** WebDAV / `\\*` paths.
13. **Is `.mcp.json` the full server list?** No; user-level servers and plugins add more.
14. **Do GitHub credentials enter cloud VMs?** No; a proxy attaches them server-side.
15. **What pushes does the proxy reject?** Branch deletions and non-branch refs like tags.
16. **How should vulnerabilities be reported?** Privately via HackerOne with reproduction steps.

## Flashcards

| Front | Back |
|---|---|
| Certifications | SOC 2 Type 2, ISO 27001 |
| Default interactive mode | Auto |
| Auto mode reviewer | Classifier model |
| Manual mode start | Read-only |
| Configure sandbox | `/sandbox` |
| Audit permissions | `/permissions` |
| Accept Edits commands | `mkdir touch rm mv cp sed` |
| Allow curl rule | `Bash(curl *)` |
| Block a command | `permissions.deny` |
| Unmatched commands | Fail closed (ask) |
| macOS credentials | Keychain |
| Linux credentials | File mode `0600` |
| Windows risk | WebDAV |
| Report odd behavior | `/feedback` |
| Project MCP file | `.mcp.json` |
| Cloud isolation | Anthropic-managed VM |
| GitHub creds in VM? | No — proxy |
| Blocked pushes | Branch deletes, tags |
| Remote Control execution | Local machine |
| Settings-change hooks | `ConfigChange` |
| Usage monitoring | OpenTelemetry |
| On-demand review | `/security-review` |
| Vulnerability channel | HackerOne |
