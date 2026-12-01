---
name: gmh-ui
description: Design, build, or review product UI and dashboards with clear actions, useful results, compact layout, SF Pro type, and Nucleo icons. Use for frontend UI work unless the user gives a different design direction.
---

# GMH UI

Build the smallest complete user task. Make the UI clear before you style it. Follow a different design direction when the user gives one.

Apply these standards during initial construction and every revision. Default to the smallest complete interface. Add an element only when it serves a concrete user need.

Use the user's approved examples and corrections to guide related screens. Preserve those decisions through redesigns.

## Exercise design judgment

Identify the user's immediate task, the main content, the next meaningful action, and the state they need to understand. Before composing the screen, establish what its key concepts and numbers mean, how they affect the user, and which product rules are verified. Existing UI and data fields describe the implementation; their presence alone does not justify displaying or emphasizing them. Resolve material uncertainty from the product's behavior and contracts before presenting it as fact.

- Give each screen a clear visual leader: the puzzle, document, result, resource, or problem the user came to work on. Make surrounding navigation, branding, instructions, and metadata proportionate to their usefulness.
- Choose prominence according to what users need to decide or do, rather than the available data or a familiar dashboard pattern. Express importance through placement, spacing, contrast, and type. Reserve strong emphasis for meaningful content and primary actions. Give assistance and secondary actions quieter treatment. Separate actions that abandon work, reveal answers, or carry a consequence.
- Make related views feel like one product. Share navigation, terminology, controls, and state conventions. Adapt the working area to each task while preserving the product's character.
- Keep progress, feedback, and actions close to the content they describe. Align related edges. Make the relationship between an action and its outcome easy to follow.
- Design the rhythm of interaction. Give users enough time to understand feedback and inspect results. Choose automatic progression, explicit continuation, and interruption behavior according to the task.
- Make result language exact. Base success labels on the actual outcome. Distinguish successful completion, incomplete work, assistance, skipping, and failure where they affect the task. Show the evidence or review needed to understand the outcome and choose the next action.

Use restraint to clarify importance while preserving the product's character. For a substantial visual redesign, establish an art direction suited to the experience before composing screens. A game's personality should come through its playable objects, artwork, feedback, and pacing. Colorful buttons alone do not establish an art direction.

When the user names an interactive reference, inspect its relevant interaction before claiming to reproduce its feel. Identify what makes it effective and adapt those principles to the product. Disclose access limits.

## Remove friction before styling

- For a utility, open on the work itself. Do not add a homepage, dashboard, onboarding, or sign-in step before the main action unless the task or access requirements need it. Presentation and marketing pages have a different purpose; follow that purpose when requested.
- Before styling, review what the screen contains. Consider removing, combining, or relocating elements that make the task harder to understand. Two fields need separate purposes the user understands; separate internal storage or model instructions do not establish that need. Simplify the structure before polishing its labels and spacing.
- Make each visible element earn its place: does it help the user act, understand important state, avoid an error, or recover? “It might be useful” or “it makes the screen look complete” is not enough.
- Keep information needed to decide or act visible at the point of use. Put brief optional explanations near the relevant item through accessible help; use a separate page for guidance that needs sustained reading, navigation, or examples. Choose the depth according to the task, rather than making every explanation permanent or hiding essential facts in tooltips. Do not make the user dismiss or fill in optional features to proceed.
- Preserve useful hierarchy and context. A short section label or quiet divider can make a sparse screen easier to scan. Remove redundant explanation, not the information that makes controls understandable.
- Before adding copy to qualify or defend a confusing design, reconsider the concept, label, grouping, or interaction. Try deletion or a clearer design first; retain explanations that users need to make an informed choice.
- Name the action, target, result, and consequence where that information affects a decision. Let surrounding context do its share; do not repeat an obvious instruction beside a self-explanatory control.
- Make every visible control do what its label says. Remove controls and links that do not work.

For example, an event poll can begin with an event title and Create, then show the event, sharing action, response controls, and guest list. A later request for a guest-list label or optional date picker adds that specific help; it does not justify restoring the dashboard or extra form fields. This is an example of the decision process, not a layout to copy into every app.

## Components and layout

- Inspect the existing routes, components, state, and data before adding UI. Reuse a matching component or improve a shared UI part when that makes the current task simpler.
- When establishing or extending a design system, consolidate shared decisions and give components clear owners. Keep shared colors, spacing, type, and motion in the existing system; keep component-specific geometry with its component. Do not convert every existing constant into a token or preserve competing definitions merely to avoid changing them.
- Prefer the project's existing components and installed libraries. Consult external libraries only when a required component is missing; read [component sources](references/component-sources.md) only then. Check that any selected component supports the required behavior, accessibility, and visual rules.
- Use a 4px spacing grid. Use 8px between related items, 16px between groups, and 24px between main sections. Align related text and controls to shared edges; adjust only when content needs more room.

## Polish the remaining interactions

- The quality bar is polished, distinctive, and beautifully restrained. Put creative work into the task itself, rather than adding more UI around it.
- Do not default to the same generic entrance fades and slides across unrelated elements. Connect motion to the user's action and the relationship between the old and new states; keep idle elements quiet. Choose timing and easing for the interaction, and honor reduced-motion preferences.
- Keep prior actions and useful context visible or easy to inspect. Preserve the user's place as state changes.
- Preserve the user's work through secondary interactions. Opening, cancelling, or saving a picker must not clear another field or submit the main form. Verify the sequence the user actually follows, including entering text before opening a dialog.

## Type and icons

- Use SF Pro as the primary font family. Use regular and medium weights only.
- Use 13px as the base size. Use only 12px, 13px, 14px, 16px, 18px, and 24px. Do not use a size above 24px, including for titles.
- Never make a custom SVG icon. Use `@nucleoicons` for each needed icon, with a 1px stroke. Keep icons quiet and aligned with the 13px base size.
- Keep primary task actions clearly named. For familiar secondary actions, prefer icon buttons with tooltips when the icon clearly identifies the action. Give each icon button an accessible name. On touch screens, show the action label beside the icon or use a text button; do not rely on a hover tooltip.
- Do not use Unicode characters, text symbols, or emoji in place of icons. If `@nucleoicons` is not available, use a clear text label or remove the icon. Do not add an icon package for a control that does not need an icon.
- Avoid terminal-style UI. Use sentence-case sans-serif text; reserve monospace for actual code, JSON, commands, and identifiers. Do not use all-caps labels, eyebrow text, or decorative status metadata.

## Review the finished experience

Inspect the rendered workflow from entry through its outcome. Review hierarchy, spatial relationships, interaction timing, and the truthfulness of every relevant state label.

- Support the same tasks on mobile and desktop. Test the main task from start to finish and each visible control on mobile and desktop, checking for clipped text, hidden actions, and lost context.
- Use realistic content: long names, dense datasets, narrow screens, and relevant unsuccessful outcomes. Sample data must reflect verified product behavior; do not invent plans, allowances, charges, or guarantees to fill a mock. Identify synthetic values in the review evidence and keep unresolved product decisions explicit. Verify that focus, drafts, context, and recovery survive the user's actual sequence of actions.
- Complete the workflow with a keyboard. Check that controls are reachable and operable, focus remains visible, and focus returns to a useful place after a dialog closes.
- Check that controls and form fields have accessible names that describe their purpose. Associate field labels with their inputs.
- Exercise touch controls using touch input. Make their targets large enough and spaced so users can select them without activating nearby controls. For gesture controls, check taps, drags, flicks, direction changes, cancellation, and recovery from bounds where relevant. Mouse dragging in a narrow browser establishes mouse behavior, not touch behavior. Distinguish browser touch emulation from physical-device verification.
- Increase text size and browser zoom. Check that text remains readable and controls, labels, and actions remain usable without clipping or overlap.

Editorial review is required before completion or publication. Read the screen without relying on the designer's explanation: what does it appear to promise, what can the user do next, and what avoidable questions does it create? Fix misleading implications and unnecessary concepts before polishing their wording. Judge completion by how clearly users can understand and complete the task; visual polish and passing checks alone are insufficient.

Inspect every affected state in the rendered interface on mobile and desktop, including feedback, results, dialogs, and recovery.

Review each visible element and string. Remove obvious-action narration, repeated labels, completion captions, implementation commentary, unnecessary disclaimers, and decorative metadata. Keep essential instructions, units, consequences, accessibility, and recovery.

Communicate through the interaction, layout, and meaningful values wherever possible. Put optional explanations and provenance behind an appropriate Help or Source control.

Apply the same scrutiny you would use if the user explicitly requested an exhaustive audit of unnecessary UI and copy. Fix the findings within the requested scope before declaring completion. Passing automated checks does not establish editorial or design quality.

Run the project's required UI checks. Treat automated checks as evidence for the properties and states they inspect. Report findings, unmeasured properties, and incomplete coverage accurately.

Finish the requested experience thoroughly. Keep further polish within the user's scope.

For screenshots and recordings that you share, follow the landscape default and portrait exceptions in [PR visual evidence](../pr-visual-evidence/SKILL.md).
