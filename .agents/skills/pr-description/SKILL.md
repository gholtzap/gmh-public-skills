---
name: pr-description
description: Write or revise pull request titles and descriptions from the current task, actual changes, and available evidence, in gmh's direct, user-first style. Use for title-only, description-only, or combined PR-writing requests.
---

# Write PR titles and descriptions

Explain the change to a reader who has not used this part of the product. The description must make sense without a separate explanation in chat. Assume the reader has not read the code, issue, conversation, or earlier PRs.

## Choose the requested output

- For a title-only request, return exactly one title line without labels, bullets, or an explanation.
- For a description-only request, return the PR body without adding a title.
- When asked for both, or to draft PR text without specifying one part, return one title and one description, clearly separated.
- Keep the title and description focused on the same final change.

## Ground the change

- For a title-only request, prefer the current user request, recent conversation, and changes already inspected. If the main change is clear, do not gather more context.
- When that context is absent or too thin, confirm the current directory is the intended Git repo. Inspect `git status --short`, `git diff --cached --stat`, and `git diff --stat`; read targeted diffs only when needed. For a title-only request with no usable session context and no uncommitted changes, return `No uncommitted changes to title.`
- For a description, read the final diff and available PR context, user notes, tests, and captured results. Identify the problem or goal, the resulting behavior, and the cause or design decision when relevant.
- Describe the final change. Leave out abandoned approaches, authoring history, and file inventories. Include an implementation detail only when it explains the result or a decision the reviewer must assess.
- Preserve wording the user has approved, including concrete examples. Do not replace it with internal terms. Keep useful links, prerequisites, and required checkboxes; remove material the user has rejected.
- For performance, cost, or capacity changes, retain the strongest verified before/after measurements, with units, workload, and relevant conditions or limits. Keep a short result even when linking to evidence. Do not replace measured gains with test counts, present targets as results, or generalize beyond the measured scope.
- Never invent tests, screenshots, outputs, incidents, issue links, or rollout facts. If evidence is thin, make the description thinner. A draft does not authorize publishing or rollout work.

## Write the title

- Write one title of at most 12 words.
- Lead with a specific action and object. Prefer the main user-visible outcome or dominant change over implementation details. For unrelated edits, title the most important change.
- Use plain English and remove filler. Avoid vague titles such as "Updates" or "Misc changes".
- Use sentence case.
- Name the behavior, not the code. Leave out identifiers, field names, HTTP methods, status codes, routes, and symbols such as `>`. Write "Stop archived agents from being scheduled again after an edit", not "Prevent archived scheduled agents from writing phantom nextRunAt".
- Avoid quotes, trailing punctuation, ticket prefixes, and conventional-commit prefixes unless the user asks for them or the repository requires them.

For a title-only request, stop here. Use the following guidance when writing a description.

## Explain the problem and result

Lead with the problem or goal and the resulting behavior. Open with something a user or operator sees or does, never with a function, file, or table name. For a fix, explain the affected action and what changes. For a feature, explain what someone can now do. For refactoring or infrastructure work, explain the maintenance or operational benefit and any behavior changes. Describe the result before implementation details. Explain a cause only when it helps the reader understand the change or assess a decision.

Use terms the reader can understand without knowing the code. Say "the colours you chose" before introducing an internal name such as "palette B". Explain a product term when it is needed to follow the action. Introduce the affected behavior before naming the fix or dependency. Avoid openings such as "the reported issue" and unexplained app names; use the relevant situation instead, such as "a dialog opens over an SVG map."

Connect the sentences: each should develop something the reader now understands from the previous one. A list of individually correct statements about a bug, dependency, and tests is not a coherent explanation. Describe the situation, what goes wrong, and what changes without forcing a fixed paragraph format.

Identify the actual kind of failure. Distinguish a missed defect, an incorrect warning on valid behavior, and a check that could not finish. Do not describe a false-warning fix as new detection of bad code.

Keep concrete details that help the reader picture the result. A light mint background with teal buttons is more useful than an unexplained letter. Describe the failure at the useful level: "switches to another unrelated theme" is enough when the exact wrong colours do not affect the explanation. Keep exact values when they define the bug.

A short Before the fix / After the fix block can make the difference clear. Distinguish explanatory examples from captured results. Do not present an invented example as an observed incident.

Use this approved example as a model for plain language, not as a fixed template:

> You choose a light mint background with teal buttons, then click **All previews** to see those colours on different website designs.
>
> **Before the fix:** the previews switch to another unrelated theme.
>
> **After the fix:** the previews keep your light mint background and teal buttons.

Put each change to an API response, a default, or stored data on its own line that starts with **Behavior change:**, and say who must adapt. Never leave one inside verification notes or at the end of a list, where a reviewer will miss it.

For new functionality, state what someone can now do. Give a concrete example when it helps. Introduce terms such as normalization or reconciliation only after the reader understands the problem. Mention older API behavior, a migration, a flag default, or a dependency only when it explains an important decision.

## Keep the shape small

- A small fix can take one to three sentences. A moderate change can use a few short paragraphs and one revealing example. A larger change can use flat bullets for distinct behavior changes. This is a reasoning sequence, not a fixed template.
- Use a direct conversational voice, plain words, contractions, and specific verbs. Casual fragments or first person are fine when natural. Do not force lowercase or typos.
- This skill overrides any default PR layout from your tools, including `## Summary` with `## Test plan`. Don't use headings such as `Summary`, `Change`, `What changed`, `Other changes`, or `Verification`; write a short explanation instead.
- Do not add `Testing`, `Test plan`, or `Rollout/revert plan` sections by default, including the same boilerplate under another name. Add them only when the user or a repository instruction requires them; an optional template is not a requirement.
- Omit routine test counts, passing-test statements, CI summaries, commands, and verification inventories unless requested or required. Don't mention tests that fail for reasons unrelated to the change; if a reviewer needs that, put it in a PR comment. Perform the checks and keep their records separately. Use evidence that explains the product change, such as an observed before/after result or a relevant measurement. State material limitations briefly.
- For stacked work, link actual prerequisites or follow-ups and state the stack position. Leave out routine deploy and revert instructions, generic scope disclaimers, repeated conclusions, and edge-case inventories. Keep an edge case only if it defines behavior a reviewer needs to understand.

## Use evidence that shows the result

For every PR, decide before you save the description whether another medium would help the reader understand the change better than text alone. Do not wait to be asked. Use any medium the PR can show, and match it to the change:

- a screenshot when the reader must see the problem or result, or a before-and-after pair for a visible UI change
- a short recording when the sequence of actions, motion, or timing matters
- a diagram when the change is about a flow, states, or how parts connect
- a table or chart when measurements are easier to compare side by side
- an exact log or output excerpt for changes to diagnostics

This list is not a limit. Use another medium when it explains the change better.

Add media only when it belongs there. If the text already gives the reader the full picture, leave it out. For example, a PR that starts reporting stretched photos needs a screenshot of a stretched photo, because the reader has to see the distortion. A PR that stops the same mistake from being reported twice does not need one. Keep the media focused and briefly explain what to notice.

Choose the smallest useful evidence that supports the claim. A concise input and before/after example may explain the change; claims about actual execution need captured results. A generated or intercepted message proves its content, not delivery or rendering. Do not add weak evidence merely to fill a section. Verify a shortened code example before calling it a reproducer; otherwise label it as an explanatory excerpt. A plausible snippet is not proof that the old version exhibits the problem.

When creating or revising screenshots, videos, or their captions, use [PR visual evidence](../pr-visual-evidence/SKILL.md) if available. The evidence must show the same behavior described in the PR. Explain whether an image shows broken UI, valid UI incorrectly flagged, or a changed checker result. If the page looks identical before and after, use one relevant screenshot with the actual changed output rather than two identical images that suggest a visual fix. If that skill is unavailable, keep captions understandable on their own and inspect the finished media before attaching it.

Keep required review-app data separate from the explanation. Preserve the parser's expected fields and code fence. If the format supports it, put this machine data in a collapsed section with a clear label. Do not remove it just because it is not useful prose, and do not use it as a substitute for an explanation.

Use multiple examples only when they explain distinct cases. Label them clearly for the reader; no fixed numbering or heading format is required.

## Check the description as an unfamiliar reader

Before returning or saving a description, read it without relying on the conversation or source code. Revise it until the reader can explain the affected situation, the precise problem, and the improvement. Check that the sentences form one explanation, names and terms have enough context, and any code or image supports the stated result. Do not add this checklist to the PR body.

Use this rejected and approved pair to check technical explanations. It is an example of the writing decision, not a template for every PR.

**Rejected:**

> The reported native Help dialog over an SVG map has readable text, but Lintapple reports its contrast as unmeasured. Pin the published Axe 4.14.1 release, which fixes this case.

This starts in the middle of an incident and then switches to an implementation instruction. The reader has not been told what situation matters or what the warning means. An unexplained app name and a list of passing tests would not supply that context.

**Approved:**

> Lintapple can ask for manual contrast review on readable text when a dialog with a solid background opens over an SVG map. This updates Axe, the accessibility checker Lintapple uses, to 4.14.1 so it can measure the text correctly. In the affected example, the text now passes with a **14.37:1** contrast ratio. The page’s appearance does not change.

Return only the requested title, description, or clearly separated pair. Do not add a separate account of how you wrote it.
