# Prompt Library — Study Notes

> **Source:** [Prompt library – Claude Code Docs](https://code.claude.com/docs/en/prompt-library)
> **Captured:** 2026-12-13
> **Note:** These are my own study notes, paraphrased. They do not copy the original page. Check the source for the authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What the page is
The page is a collection of copy-ready prompts for Claude Code, tagged by task and by role. It is meant for exploring new ways of working, or for when you don't know where to start. The prompts come from Anthropic guides. They are starting points, not fixed scripts. Each prompt has a "Why this works" note that explains the pattern behind it.

> ⚠️ **Capture limitation flagged:** the library itself (the filterable cards tagged by task and role) is loaded interactively and **did not appear in the fetched text**. These notes cover the explanatory sections only: the six patterns, the sources and the next steps. Browse the live page for the individual prompts. The page also refers to "the prompts above", but no prompts appeared above that text in the static capture.

### The six patterns that make prompts work
1. **Describe the outcome, not the steps.** State the goal and let Claude find the files. A good prompt can work without naming a single path.
2. **Give it a way to check its own work.** Include run, test, compare or verify in the prompt, so Claude keeps iterating rather than stopping after one attempt.
3. **Point at a reference.** Name an existing file, test or pattern to copy, so new code stays consistent.
4. **State a measurable target.** For performance or coverage goals, give the metric and the threshold, for example a bundle-size limit.
5. **Give it the artifact.** Paste errors, logs, screenshots or plan output, or use `@file` (for example `@build.log`). Claude reads the source itself rather than your description of it.
6. **Say how you want the answer.** Name the format, length or audience. An output style can make a format the default.

### Where the prompts come from
Common workflows, Best practices, "How Anthropic teams use Claude Code" (engineering, product, design, data, legal, marketing and security), the Scaling agentic coding guide, and free video courses.

### Next steps
- Once a prompt works, save it as a **skill** so anyone on the team can run it as a `/command`.
- Record what Claude learned in **CLAUDE.md**.
- Use **plan mode** for large or risky changes, so you see the file list before any edits.
- For team rollout, see the admin and policy pages and the billing pages.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Prompt library | A curated, tagged set of ready-to-use prompts | A recipe box |
| 2 | Task tag | Groups prompts by the kind of work | Recipes sorted by meal |
| 3 | Role tag | Groups prompts by job function | Recipes for chefs vs bakers |
| 4 | Starting point, not script | Adapt prompts to your project | A recipe you can change |
| 5 | "Why this works" | Explains the pattern behind a prompt | The secret behind the recipe |
| 6 | Outcome over steps | State the goal, not the procedure | "Make the room clean," not "pick up sock 1" |
| 7 | Self-verification | Ask Claude to run, test or compare its result | Checking your own homework |
| 8 | Iteration loop | Claude keeps trying until the check passes | Trying again until it's right |
| 9 | Reference pattern | Point to existing code to imitate | "Draw it like that one" |
| 10 | Consistency | New code matches existing conventions | Matching socks |
| 11 | Measurable target | A metric plus a threshold that defines done | "Under 200 means you win" |
| 12 | Unambiguous completion | A clear finish line | Knowing when the race ends |
| 13 | Artifact over description | Give the real log or error, not a retelling | Show the scraped knee, don't describe it |
| 14 | `@file` reference | Attach a file directly in the prompt | Handing over the actual paper |
| 15 | Answer format | Specify format, length and audience | "Tell me as a picture book" |
| 16 | Output style | Makes a response format the default | Always answer in the same voice |
| 17 | HTML explainer | Ask for an HTML page with a diagram | A poster instead of a speech |
| 18 | Skill | A saved, reusable prompt run as `/command` | A recipe card everyone can use |
| 19 | CLAUDE.md | Persistent conventions across sessions | The fridge note |
| 20 | Plan mode | Review the file list before edits | Look at the blueprint first |
| 21 | Anthropic source guides | Workflows, best practices, team case studies | The cookbooks the recipes came from |
| 22 | Scaling agentic coding guide | Enterprise adoption guide | The big-kitchen manual |

## Frameworks and mental models

**1. The six-part prompt checklist**

| Pattern | Ask yourself |
|---|---|
| Outcome | Did I say *what*, not *how*? |
| Verify | Did I say how to check it? |
| Reference | Is there an example to match? |
| Target | Is "done" measurable? |
| Artifact | Did I paste the real evidence? |
| Format | Did I say how I want the answer? |

**2. Weak → strong prompt upgrade**
```
"fix the build"
  + artifact   → "why is the build failing? @build.log"
  + verify     → "...fix it and rerun the build until it passes"
  + format     → "...then summarize the cause in 3 bullets"
```

**3. From one-off to repeatable**
```
Prompt works once → save it as a skill (/command) → capture conventions in CLAUDE.md
                 → for risky changes, run it in plan mode
```

**4. Pattern → failure it prevents**

| Pattern | Prevents |
|---|---|
| Verify | Stopping after one unchecked attempt |
| Reference | Inconsistent style |
| Target | Endless or vague optimizing |
| Artifact | Claude working from your paraphrase |

## Short quotes
1. "They're starting points rather than scripts." — *Intro*
2. "Describe the outcome, not the steps." — *What makes these prompts work*
3. "Claude reads the source instead of your description of it." — *What makes these prompts work*

## Q&A
1. **What is the prompt library for?** Trying new ways of working, or getting started when you're unsure what to ask.
2. **Should you use the prompts word for word?** No. They're starting points to adapt.
3. **Why describe outcomes rather than steps?** Claude can find the files and the approach itself.
4. **How do you stop Claude from stopping after one attempt?** Include a verification step, such as run, test, compare or verify.
5. **How do you keep new code consistent?** Point to an existing file or pattern to match.
6. **When should you give a measurable target?** For performance or coverage goals, so that "done" is clear.
7. **Why paste the log instead of describing it?** Claude works from the real source rather than your summary of it.
8. **How do you make a response format the default?** Set an output style.
9. **What do you do once a prompt works well?** Save it as a skill, so the team can run it as a `/command`.
10. **Where should learned conventions go?** CLAUDE.md.
11. **What helps with large or risky changes?** Plan mode, which shows the file list before any edits.
12. **Where do the library's prompts come from?** Anthropic's guides: common workflows, best practices, team case studies and the scaling guide.
13. **What is missing from these notes?** The individual tagged prompts, which load interactively and didn't appear in the capture.

## Flashcards

| Front | Back |
|---|---|
| Pattern 1 | Describe the outcome, not the steps |
| Pattern 2 | Give Claude a way to check its work |
| Pattern 3 | Point at a reference |
| Pattern 4 | State a measurable target |
| Pattern 5 | Give it the artifact |
| Pattern 6 | Say how you want the answer |
| Attach a log in a prompt | `@build.log` |
| Default answer format | Output style |
| Reuse a good prompt | Save it as a skill → `/command` |
| Persist conventions | CLAUDE.md |
| See files before edits | Plan mode |
| Library tags | Task and role |
| "Why this works" | The pattern behind each prompt |
| Verification verbs | run, test, compare, verify |
| Example measurable target | Bundle size under a set KB limit |
