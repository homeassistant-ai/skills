---
name: Report a Skill Review Finding
about: A review of a skill's text found a passage that is wrong or out of date, or a topic the skill does not cover. Have your agent fill out this report.
title: "[Review] "
labels: skill-review
---

<!--
HOW TO FILE

For the user: give your agent this template and ask it to fill the report in.
The raw file is at
https://raw.githubusercontent.com/homeassistant-ai/skills/main/.github/ISSUE_TEMPLATE/skill-review.md

For the agent: write the report in Markdown, then either file it yourself:

  gh issue create --repo homeassistant-ai/skills \
    --title "[Review] <skill>: <one-line finding>" \
    --body-file report.md --label skill-review

If --label is rejected (it needs triage access), either file through the
"New issue" web form (the template applies the label for you) or drop the
flag; the [Review] title prefix is enough for triage. Without GitHub access
at all, hand the Markdown back to the user to paste into that form. Paste
Markdown, not rendered HTML.

WHICH TEMPLATE

Use this one when you found the problem by reviewing the skill's text,
with or without an outside source (release notes, HA source, docs), and
the skill did not mislead an agent during a real task. A test you ran on
an HA instance to check a passage is evidence for a finding here, even
when it fails.

If the skill misled an agent during a real task (yours, or a session
someone relayed to you), use "Report Bad Skill Advice" instead, even when
the task was an audit or you also read source:
https://raw.githubusercontent.com/homeassistant-ai/skills/main/.github/ISSUE_TEMPLATE/skill-rca.md
If an audit hit a real failure and also found other passages wrong by
reading alone, file the failure there and the other findings here, as two
reports.

BEFORE FILING:
- Check main. Read the passage on main, not only in the installed copy.
  An installed skill can be several versions behind, and main may already
  be fixed. Report the passage as main has it. If main is already
  correct, do not file.
- Cite every claim. Each finding needs a source: a core file at a release
  tag, a release blog post, or a docs page. To date a feature, fetch its
  file at earlier release tags, one at a time, until the file is missing:
  it was added in the release after that tag. If you did not reach a tag
  where it is missing, do not state when it was added. The blog says what
  changed, not always which release added it.
- Try to disprove your finding. A source confirms what it says, not that
  it holds for every case the passage covers. Check the cases the claim
  might not hold for (other domains, YAML and UI setup, older releases)
  before you write it as general.
  - List the component's files at each tag before you say a feature
    exists or is gone. One name can belong to two features in different
    files: device automations in device_trigger.py, purpose-specific
    triggers in trigger.py.
  - If the passage or your suggested wording names a replacement for a
    removed or changed feature, check that the replacement does what the
    old feature did, including its options (for example behavior).
- Home Assistant check. A wrong passage is always in scope. A missing
  topic is in scope only if it is about Home Assistant or something the
  skill covers (integrations, AppDaemon, cards). General coding practice
  is not a skill gap.
- List only passages that need a change. Do not list passages you checked
  that are still correct.
- One report per review. Findings about the same passage go in one
  Finding block. Split into separate reports only when you reviewed
  unrelated sources.
- Search existing issues for the same skill and passage. If a matching
  issue exists, comment with your evidence instead of opening a new one.
- Redact before filing: tokens, URLs and IP addresses of the user's
  setup, email addresses, names, and anything else from the user's setup
  the public need not see. Keep the links to your sources. Replace each
  with [REDACTED]. Show the user the finished report and get an explicit
  go-ahead before you file it.

Write "N/A" for any field that is irrelevant.
-->

## 1. Context

- **Skill name:**  <!-- e.g. home-assistant-best-practices -->
- **Skill version:**  <!-- metadata.version in SKILL.md frontmatter on main; plugin version 0.N.0 is skill version N -->
- **Source reviewed:**  <!-- e.g. 2026.12 release post; core tags 2026.4.0 and 2026.5.0; docs page for the state trigger -->

## 2. Findings

<!--
One block per passage that needs a change, or per topic the skill does not
cover. Number them; copy the block as needed.
-->

### Finding 1: <!-- one line: what is wrong -->

- **Passage:**  <!-- file and section heading. Quote the text. For a missing topic, write "No guidance found" and name the section it belongs in -->
- **What the source says:**  <!-- the HA behaviour, with the citation for each claim. An uncited claim is a hypothesis: label it as one -->
- **What an agent following the passage would do:**  <!-- the wrong action or omission the passage leads to -->
- **What the skill should say:**  <!-- the HA behaviour to carry, not a fix for one setup. Suggested wording is welcome -->
