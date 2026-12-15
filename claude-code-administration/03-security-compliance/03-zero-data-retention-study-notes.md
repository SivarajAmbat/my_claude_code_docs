# Zero Data Retention — Study Notes

> **Source:** [Zero data retention – Claude Code Docs](https://code.claude.com/docs/en/zero-data-retention)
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

### What ZDR is
Zero Data Retention (ZDR) is an option for qualifying Claude for Enterprise accounts. With it on, Claude Code prompts and responses are processed live and not kept by Anthropic once the reply is returned. The exceptions are legal requirements and misuse handling. ZDR is not part of the standard Enterprise plan, and admins cannot switch it on themselves. Anthropic must enable it after an eligibility check.

### HIPAA and BAA
Enterprise orgs with HIPAA enabled can bring the Claude Code CLI and the Desktop Code tab under their BAA without ZDR, once the HIPAA configuration is applied to Claude Code (local mode) and Cowork (local mode). Orgs without that configuration still need ZDR for BAA coverage. ZDR on Enterprise still comes with admin tools: per-user cost controls, an analytics dashboard, server-managed settings and audit logs. It covers Anthropic's own platform only. Bedrock, Google Cloud's Agent Platform and Microsoft Foundry follow their own retention rules.

### Scope
ZDR covers Claude Code inference on Enterprise and is set **per organization**. A new org under the same account is not covered automatically. Each one needs a separate request.

### Routing traffic to the ZDR org
Coverage depends on which org a request authenticates into. A personal login, or an API key from another org, is not covered. To force logins into the ZDR org, deploy the managed settings `forceLoginMethod` and `forceLoginOrgUUID`.

### Covered vs not covered
- **Covered:** model inference calls from Claude Code, for every model the ZDR org can use. Some models keep data by default (see Model availability below).
- **Not covered:** claude.ai chat, Cowork, Artifacts (including Claude Docs/Sheets, which are kept until deleted unless a retention period is set), Claude in Chrome, Claude Code Analytics metadata (emails, usage stats; contribution metrics are not offered under ZDR), user and seat admin data, and third-party integrations or MCP servers.

### Features disabled under ZDR
Features that need stored prompts or completions are blocked on the backend: cloud sessions (including ones started from Desktop), unified Chat and Cowork, Claude Tag, Artifacts in Claude Code, feedback commands (`/feedback`, `/bug`, `/share`) and Remote Control. The block holds whatever the client shows. Trying one returns a policy error. Future features that need storage may also be disabled.

### Model availability
The Fable models (5.2, 5.1, 5) keep data by default. Whether a ZDR org can use them depends on Covered Models policies, not on Claude Code. If an org can't use them, they are missing or greyed out in `/model`, and the server rejects them. Fable isn't the default model, and the alias mentioned resolves to Opus. *(Flag: the alias name is missing from the captured text.)*

### Policy-violation retention
Even under ZDR, data from flagged sessions may be kept for up to **2 years**, and data can be kept when the law requires it.

### Requesting ZDR
Contact sales or your account team. They file the request, Anthropic checks eligibility, and every enablement action is audit-logged. Teams already on ZDR through pay-as-you-go API keys can move to Enterprise to get admin features and keep ZDR.

> ⚠️ **Source inconsistency flag:** Several link targets are empty in the captured page (for example "See ." and "see the  for a list"). The referenced pages could not be identified from the text alone.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Zero Data Retention (ZDR) | Prompts and responses aren't stored after the reply is returned | Claude reads your note, answers, then shreds it |
| 2 | Claude for Enterprise | The business plan ZDR is offered on | The big-company membership |
| 3 | Qualified account | An org Anthropic confirms is eligible | You have to pass the entry test |
| 4 | Separate enablement | Anthropic switches it on, not the admin | Only the shop owner has the key |
| 5 | BAA | Business Associate Agreement for HIPAA data | A promise to guard health secrets |
| 6 | HIPAA configuration | Org setup that brings local-mode Claude Code under a BAA without ZDR | Another safe road to the same castle |
| 7 | Local mode | Claude Code and Cowork running on the user's machine | Playing at home, not at the park |
| 8 | Eligible Services | The list of services a BAA covers | The list of rides your ticket works on |
| 9 | Per-organization scope | ZDR is set org by org | Each classroom needs its own permission slip |
| 10 | New organization | Not covered until ZDR is enabled for it | A new room starts without the rule |
| 11 | `forceLoginMethod` | Managed setting that limits the login method | Only one door allowed |
| 12 | `forceLoginOrgUUID` | Managed setting that pins logins to one org | You must wear the right team shirt |
| 13 | Personal account | Logins outside the ZDR org aren't covered | Your own diary isn't in the school's safe |
| 14 | Inference call | A model request and its response | Asking Claude a question |
| 15 | Direct platform | Anthropic's own API/service, the only place ZDR applies | Anthropic's own shop |
| 16 | Third-party clouds | Bedrock, Agent Platform, Foundry follow their own policies | Other shops, other rules |
| 17 | Not-covered features | Chat, Cowork, Artifacts, Chrome, analytics metadata, admin data, integrations | Things outside the shredder |
| 18 | Artifacts | Generated docs/sheets, kept until deleted | Drawings pinned to the wall |
| 19 | Claude Code Analytics | Stores usage metadata, not prompts | Counts how often you play, not what you said |
| 20 | Contribution metrics | Not available to ZDR orgs | No scoreboard for ZDR teams |
| 21 | Backend block | Server refuses disabled features whatever the client shows | The gate is locked even if the sign says open |
| 22 | Cloud sessions | Disabled because they store history on servers | Can't leave your game saved at the park |
| 23 | Remote Control | Disabled because it syncs transcripts via servers | No walkie-talkie copy of the chat |
| 24 | Claude Tag | Disabled because it keeps channel memory | No group-chat memory book |
| 25 | Feedback commands | `/feedback`, `/bug`, `/share` send conversation data, so they are blocked | Can't mail your homework to the teacher |
| 26 | Covered Models policy | Decides whether retention-default models are allowed | House rules on which toys need saving |
| 27 | Fable models | Models that keep data by default | Toys that always keep a photo |
| 28 | Policy-violation retention | Flagged sessions may be kept up to 2 years | Rule-breakers' notes get saved |
| 29 | Audit-logged enablement | Every enablement action is recorded | Someone writes down who flipped the switch |
| 30 | PAYG-to-Enterprise migration | Move API-key ZDR to Enterprise for admin tools | Upgrading your ticket but keeping the shredder |

## Frameworks and mental models

**1. Is this session ZDR-covered?**
```
Anthropic direct platform? ── no ──> Cloud provider's own policy
        │ yes
Authenticated into the ZDR org? ── no ──> Not covered
        │ yes
Claude Code inference? ── no (chat, Cowork, Artifacts…) ──> Not covered
        │ yes
Covered ✅ (except legal or policy-violation retention)
```

**2. Two routes to BAA coverage for Claude Code**

| Route | Requirement |
|---|---|
| HIPAA configuration | HIPAA enabled, config applied to Claude Code and Cowork (local mode) |
| ZDR | ZDR enabled for that org |

**3. Disabled feature → why**

| Feature | Storage it needs |
|---|---|
| Cloud sessions / Chat+Cowork unified | Server-side conversation history |
| Claude Tag | Channel memory and transcripts |
| Artifacts in Claude Code | Content on Anthropic infra |
| Feedback commands | Sends conversation to Anthropic |
| Remote Control | Transcript synced across devices |

**4. Rollout checklist**
1. Confirm eligibility with your account team
2. Anthropic enables ZDR per org (audit-logged)
3. Repeat for every new org
4. Deploy `forceLoginMethod` + `forceLoginOrgUUID`
5. Review data handling for MCP and other integrations separately

**5. Retention exceptions even under ZDR**
- Legal requirement → may retain
- Usage Policy flag → inputs/outputs kept up to 2 years

## Short quotes
1. "processed in real time and not stored by Anthropic after the response is returned" — *Intro*
2. "cannot be enabled from your admin settings" — *Intro*
3. "ZDR does not automatically apply to new organizations created under the same account." — *ZDR scope*
4. "These features are blocked in the backend regardless of client-side display." — *Features disabled under ZDR*
5. "All enablement actions are audit-logged." — *Request ZDR*

## Q&A
1. **Who can get ZDR for Claude Code?** Qualified Claude for Enterprise accounts, after Anthropic enables it.
2. **Can an admin turn on ZDR in settings?** No. Anthropic does it after an eligibility check.
3. **Does ZDR carry over to a new org under the same account?** No. Each org needs it enabled separately.
4. **How do you stop developers from using personal accounts?** Deploy the `forceLoginMethod` and `forceLoginOrgUUID` managed settings.
5. **Does ZDR cover Bedrock or Foundry deployments?** No. Those platforms' own retention policies apply.
6. **Is claude.ai chat covered?** No.
7. **What does Claude Code Analytics collect under ZDR?** Usage metadata such as emails and stats, not prompts. Contribution metrics aren't available.
8. **Why is Remote Control disabled?** It stores the transcript on Anthropic servers to sync devices.
9. **What happens if a user tries a disabled feature?** The backend returns a policy error.
10. **Can HIPAA orgs get BAA coverage without ZDR?** Yes, with the HIPAA configuration applied to local-mode Claude Code and Cowork.
11. **How long can data from flagged sessions be kept?** Up to 2 years.
12. **Are MCP server data flows covered?** No. Review each integration separately.
13. **What happens to Fable models in a ZDR org that can't use them?** They are hidden or disabled in `/model`, and the server rejects them.
14. **How do you request ZDR?** Through sales or your Anthropic account team.
15. **Can PAYG API-key ZDR users get admin features?** Yes, by moving to Claude for Enterprise.

## Flashcards

| Front | Back |
|---|---|
| ZDR plan | Claude for Enterprise (qualified accounts) |
| Who enables ZDR? | Anthropic, not the admin |
| ZDR granularity | Per organization |
| Managed settings that pin logins | `forceLoginMethod`, `forceLoginOrgUUID` |
| ZDR covers… | Claude Code inference calls |
| Retention for policy flags | Up to 2 years |
| Third-party clouds under ZDR? | Not covered; their own policy |
| Chat on claude.ai | Not covered |
| Cowork | Not covered |
| Artifacts retention | Kept until deleted unless a retention period is set |
| Disabled: cloud sessions | Need server-side history |
| Disabled: feedback | `/feedback`, `/bug`, `/share` |
| Disabled: Remote Control | Syncs transcript via servers |
| Disabled: Claude Tag | Keeps channel memory |
| Analytics under ZDR | Usage metrics only, no contribution metrics |
| Enforcement point | Backend, whatever the client shows |
| BAA without ZDR | HIPAA configuration (local mode) |
| ZDR admin features | Cost controls, analytics, server-managed settings, audit logs |
| Retention-default models | Fable 5.2 / 5.1 / 5 |
| Enablement logging | Every action audit-logged |
