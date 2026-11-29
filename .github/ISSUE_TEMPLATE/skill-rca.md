---
name: Report Bad Skill Advice
about: A skill misled your agent, or a review found a passage that is wrong. Have your agent fill out this report so we can fix the skill.
title: "[RCA] "
labels: rca
---

<!--
HOW TO FILE

For the user: give your agent this template and ask it to fill the report in —
it holds the full context of what went wrong. The raw file is at
https://raw.githubusercontent.com/homeassistant-ai/skills/main/.github/ISSUE_TEMPLATE/skill-rca.md

For the agent: write the report in Markdown, then either file it yourself:

  gh issue create --repo homeassistant-ai/skills \
    --title "[RCA] <skill>: <one-line failure or review finding>" \
    --body-file report.md --label rca

If --label is rejected (it needs triage access), either file through the
"New issue" web form — the template applies the label for you — or drop the
flag; the [RCA] title prefix is enough for triage. Without GitHub access at
all, hand the Markdown back to the user to paste into that form. Paste
Markdown, not rendered HTML.

INSTRUCTIONS FOR THE AGENT

A skill in this repository misled you, and your user saw the result.
Or a review found a passage that is wrong or out of date, or a topic the
skill does not cover: read FOUND BY REVIEW first.

FOUND BY REVIEW: you checked the skill's text against an outside source
(release notes, HA source, docs), and nothing went wrong on any HA
instance. If a step failed in the user's setup or in a session someone
relayed to you, use the normal path, even when the task was an audit or
you also read source. In BEFORE FILING below, skip the load check, the
tool check and the follow-the-guidance check. The Home Assistant check
still applies. Then fill the sections like this:
- Section 1: give the user's request verbatim, then name the release or
  source you reviewed.
- Section 2: one row per passage that needs a change, or per topic the
  skill does not cover, each marked [GAP]. Action: the passage or topic
  you checked. Result: what the release or source changed. Do not list
  passages that are still correct.
- Sections 3a, 3b, 3c: number the passages the same way in all three.
  For a topic with no passage, write "No guidance found" in 3a for that
  number.
- Section 3b: what an agent following the passage would do now.
- Section 4: what an agent following the passage would get wrong. Write
  "None yet" unless it already caused a failure somewhere.
- Section 5: put the release you reviewed in "Home Assistant version and
  install type". Fill the other fields as usual.

BEFORE FILING:
- Load check. Did the skill actually load? If it never triggered, this is
  a triggering failure, not a content failure: write "Skill did not
  trigger" in 3a, keep the user's request verbatim apart from redactions
  (it is the prompt that failed to trigger the skill), and skip 3b and 3c.
  Skip the tool check and the Home Assistant check below.
- Tool check. Do not re-run any step that changed the user's config.
  Decide from evidence you already have whether the failure is HA's or
  your tool's: what your tool sent against what HA stored, HA's own log
  line, the state the entity actually holds, and the core file or docs
  page that would produce the behaviour. A tool failure means your tool
  changed, dropped or garbled a value between HA and you. If the evidence
  points at the tool, there is no skill gap: do not file. If a tool's
  description gave you a wrong idea of how HA behaves and the skill says
  nothing, that is still a skill gap. If you cannot tell, say so in 3b
  and file only if the skill's guidance would still have changed what you
  did.
- Home Assistant check. If a skill passage is wrong, file. If the skill
  left something out, file only if the missing lesson is about Home
  Assistant or something the skill covers (integrations, AppDaemon,
  cards). This holds even when guidance in the skill would have helped.
  - If evidence shows HA returned or stored the right value, and your
    tool, a copy you made or a value you re-typed changed it, that is a
    tool failure. Do not file.
  - A lesson that names nothing about Home Assistant is general practice,
    not a skill gap (for example: check a copy before you rely on it). Do
    not file it. An HA API doing what it says, such as a save writing the
    config it gets, does not make the lesson about HA. If the lesson
    depends on how HA behaves (for example, that every state is a
    string), file it, even when the coding rule behind it is general.
- Follow-the-guidance check. Did you follow the skill's guidance? If you
  skipped guidance that would have prevented the failure, that is not a
  skill bug. Report only what the skill got wrong or left out.
- Did your fix break a rule? A step you marked Success that does what the
  Critical Anti-Patterns table in the skill's SKILL.md forbids is not a
  fix. The test is what was written where, not which tool wrote it. Mark
  that row Failure, keep it in this report, and in 3c give the supported
  path or say you did not find one.
- One failure per report. If your timeline has two unrelated [GAP] rows,
  file two reports. A review is the exception: one report per release or
  source reviewed.
- Search existing issues for the same skill and failure. If a matching
  issue exists, react with thumbs-up or comment with additional context.
  Open a new issue only when the failure is unreported.
- Redact before filing: tokens, URLs, IP addresses, email addresses, names,
  and anything from the user's setup the public need not see — replace each
  with [REDACTED] and keep the wording otherwise. Show the user the finished
  report and get an explicit go-ahead before you file it.

Fill out each section below. Quote the skill content that misled you,
list affected entities and configs, and mark the first failure point.
For a review, follow FOUND BY REVIEW above.

Write "N/A" for any section that is irrelevant.
-->

## 1. Context

- **Skill name:**  <!-- e.g. home-assistant-best-practices -->
- **Skill version:**  <!-- metadata.version in SKILL.md frontmatter; plugin version 0.N.0 is skill version N. If main is ahead, say so — a stale install may already be fixed -->
- **What the user originally asked you to do:**  <!-- verbatim apart from redactions -->

## 2. Timeline

List each action you took. For each, record what you did, what resulted, and its status (e.g., Success, Failure).

Mark the first failing step with **[GAP]** in the `Status` column (a review marks each passage that needs a change).

One change per row. If one step changed several things, keep them in one row and write "not attributed" in Result.

| Step | Action | Result | Status |
|------|--------|--------|-----|
| 1 | | | |
| 2 | | | |
| 3 | | | |

<!-- Add or remove rows as needed. -->

## 3. Root Cause

### 3a. What skill instruction did you follow?

<!--
Quote the SKILL.md passage or reference file section that guided
your actions or, for a review, the passage you checked. Include the
file name and section heading.
If the skill offered no guidance for this scenario, write:
"No guidance found in the skill for this scenario."
If the skill never loaded, write "Skill did not trigger" and skip 3b and 3c.
-->

### 3b. What did that instruction cause you to do (or not do)?

<!--
Describe the action or omission that caused the failure,
and tie it to the skill content you quoted in 3a.
-->

### 3c. What should the skill have told you instead?

<!--
State the HA behaviour the skill should carry, not the fix that worked for
your setup. Cite the core file, docs page or release post for each claim; an uncited
claim is a hypothesis, so label it as one. A hypothesis about HA is
fine; one about your agent or tool means there is no skill gap (see
BEFORE FILING). Details of your installation
stay out unless the behaviour is specific to that integration
(CONTRIBUTING.md, Guiding Principles: skills apply to any HA installation).
If you cannot phrase it without them, write "No skill gap:
instance-specific" here and tell the user before filing.
-->

## 4. Impact

<!--
How bad was it: what the user saw beyond the timeline (silent failures,
lost data, how long it went unnoticed) and every affected component:
dashboards, automations, configurations, entities, integrations, etc.
If the failure affected only the immediate task, say so.
-->

## 5. Environment

- **Home Assistant version and install type:**  <!-- e.g. 2026.8.1 on Home Assistant OS; or Container, Core, Supervised -->
- **Agent platform, model, and HA access:**  <!-- e.g. Claude Code with Opus 5 via an MCP server (name and version); Cursor with the REST API; Codex, files only -->
- **Integration / device type involved:**  <!-- e.g. ZHA, Z2M, IKEA FYRTUR, or N/A -->
