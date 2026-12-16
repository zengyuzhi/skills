---
name: interface-standards
description: Standards for designing, building, and reviewing a user interface - self-explanatory, progressive disclosure, spatial continuity, keyboard-first, optimistic updates, undo over confirm, edge states, context awareness, intent-driven, spacing that shows structure. Manual invocation only.
argument-hint: "phase + screen or flow, e.g. \"review the card detail page\" or \"design the invite flow\""
disable-model-invocation: true
---

# Interface Standards

Ten standards for how an interface works for the person using it: what they can understand, reach, undo, and keep track of, and whether its spacing shows what belongs together. Each standard is a procedure: when it applies, what to collect, how to judge it, and the **artifact** to show. Other visual craft (type, color, motion), accessibility audits, and copy wording are out of scope: `impeccable`, `interface-review`, and `better-writing` cover those. The repo's design system, `DESIGN.md`, and product docs win over this skill.

The evidence is the running interface. Code shows what could happen; a screenshot and an action path show what does.

## Steps

1. **Pick the phase.** If the argument names design, implementation, or review, use it. Otherwise judge from what is in hand: no screen yet is design, a screen being built is implementation, a screen or change to look at is review.

2. **Scope the target and get it running.**
   - Name the screens and the flow: the route or page, the task a user does there, and the components that render it (`rg` the route and component names).
   - Run it the way the repo says (its README, `TESTING.md`, or dev command) and open it in a browser you can drive and screenshot. Use real or fixture data, not an empty dev database, unless the empty case is the one under review.
   - Read the repo's design and product docs that exist: `DESIGN.md`, the design system, `PRODUCT.md`.

   Done when you have the screens open, a screenshot of each, and the main task's action path written as steps (click, type, key). When the interface cannot run, say why, judge from code, and mark every finding `unverified`.

3. **Run every standard**, in order. For each one, test **Applies when** against the target and name what triggered it, or say nothing did. Then **Collect**, **Judge**, and show the **Artifact**.
   - Every finding cites what you observed (a screenshot path, an action path, or the output you saw) and the `file:line` that causes it.
   - Every finding names the **cost** a user pays: an extra step, a wrong guess, a lost position, a misread group, a wait, lost work, or a dead end. A standard left unmet with no cost is not a finding. A simple screen that works stays as it is.
   - Prefer the fix that removes something (a step, a dialog, a field) over the fix that adds a control, a setting, a tooltip, or an onboarding hint.
   - A problem you notice outside the ten goes in one closing line, **Outside the standards**, with its evidence.

4. **Act by phase.** Design: change the design and redraw the artifact. Implementation: fix it in the change being written, then repeat the action path and screenshot again. Review: report only.

5. **Report** in this order:
   - **Conclusion**: one sentence.
   - **Target**: the screens, the action path, and how you ran them.
   - **Findings**, highest user cost first: standard number, claim, evidence, cost.
   - **Artifacts**: one per applied standard.
   - **Not applicable**: each remaining standard with the reason in a phrase.
   - **Outside the standards**: one line, when there is something to put in it.

| Phase | Done when |
| --- | --- |
| Design | Every screen state is drawn (standard 7); the main task's action path is written and has no step the user could skip; each destructive action is marked undo or confirm with its reason; every gap is assigned a token by relationship (standard 10) |
| Implementation | The action path runs in the browser with keyboard only; every optimistic action was seen rolling back on a forced failure; every state from standard 7 was seen on screen; the rendered gaps match the spacing table from standard 10 |
| Review | Each of the ten has an artifact or a named reason it does not apply; every finding has its observation and its cost |

## Standards

### 1. Self-explanatory

A first-time user can tell what each thing is, what it will do, and what just happened, without docs or asking.

- **Applies when** the target adds or changes a control, a label, a status display, or a message.
- **Collect** each control and status with its visible text, and what happens when it is used.
- **Judge**:
  - Does the label say the result ("Archive card"), or only a generic verb ("OK", "Submit", "Process")?
  - After the action, does the screen show what changed, where the user can see it?
  - Is any internal detail shown to the user: an enum value, an ID, a raw error code, "not implemented yet", "untested", a backend term? Each is a finding unless the user needs it to act.
  - Does an icon-only control have a meaning a newcomer would guess?
- **Artifact**: a table: control or status, visible text, what it does, guessable (yes/no).

### 2. Progressive disclosure

Show what the common task needs; keep the rest one clear step away.

- **Applies when** the target shows more than about seven controls or fields at once, or adds an option, a setting, or an advanced mode.
- **Collect** every control on the screen, and how often the main task needs it (from the action path, usage data, or the product doc).
- **Judge**: anything the main task never uses but is always visible is noise. Anything the main task needs but is hidden behind a menu or "advanced" costs a step on every use. Hidden options sit behind one entry point named for what it reveals, one level deep.
- **Artifact**: the controls in two lists, shown and behind an entry point, each marked with whether the main task uses it.

### 3. Spatial continuity

Things stay where the user left them, and moves show where things went.

- **Applies when** the target opens, closes, navigates between views, reorders, or loads content into a visible area.
- **Collect** the before and after screenshots of each transition: open a detail and go back, add or remove an item, load more, switch tabs, reload.
- **Judge**:
  - After going back, are the scroll position, selection, filters, and expanded sections the same?
  - Does a new or moved item appear where the user's eye is, or where the user put it?
  - Does content jump when data, fonts, or images arrive? (`fix-layout-shift` covers the hunt.)
  - Does the same object keep the same place and look in every view?
- **Artifact**: each transition with what was kept and what was lost.

### 4. Keyboard-first and command-driven

Frequent actions are reachable without the mouse, and named actions can be found by typing.

- **Applies when** the target is used repeatedly by the same people (a tool, an editor, a board, a list), or adds a frequent action.
- **Collect** the main task's action path done with keyboard only: Tab order, Enter, Escape, arrow keys, and any shortcuts. List the product's existing shortcuts and command palette, if it has one.
- **Judge**:
  - Can the whole action path be done without the mouse? Is focus always visible?
  - Does Enter submit and Escape cancel or close? After an action, where does focus land?
  - Does a frequent action have a shortcut, shown next to it? When the product has a command palette, is the new action in it?
  - A product with no palette does not need one for this change; judge it against the keyboard path.
- **Artifact**: the keyboard-only action path, each step with the key and where focus went, and each failure.

### 5. Optimistic updates

The screen shows the result of an action at once, and corrects itself when the server disagrees.

- **Applies when** the target saves, sends, moves, toggles, or deletes something and the server usually accepts.
- **Collect** each such action, what the screen shows while the request is in flight, and what it shows when the request fails. Force the failure: block the request in the browser's dev tools, go offline, or point at a fixture that errors.
- **Judge**:
  - Does the result appear before the server answers, or does the user stare at a spinner for a likely success?
  - On failure, does the screen roll back to the true state, say what failed, and keep the user's input so they can retry?
  - When the server's answer differs from the guess (an ID, a timestamp, a sort position), does the screen take the server's version without a jump?
  - Can a quick second click send the action twice? Can two in-flight actions land in the wrong order? (`tear` runs the orderings for NEX code.)
  - Keep a spinner for actions that often fail or that cost money or send something outside.

  The state behind this belongs in one place: engineering-standards 5, 6, and 11 cover its type, state machine, and rollback.
- **Artifact**: a table: action, shown at once (yes/no), forced failure result with screenshot, duplicate-click result.

### 6. Undo over confirm

Let people act and take it back; ask first only when it cannot be taken back.

- **Applies when** the target deletes, archives, removes a member, sends, overwrites, or otherwise destroys or publishes something.
- **Collect** each such action, whether it asks first, whether it can be undone afterwards and for how long, and what external effect it has (an email, a notification, a webhook, a payment).
- **Judge**:
  - A confirm dialog in front of a reversible action is a finding: replace it with doing the action and offering undo where the user is looking.
  - An action with an irreversible external effect keeps a confirm, and the confirm names the effect ("Send to 40 people"), not "Are you sure?".
  - Does undo restore everything, including position, selection, and related items?
  - Is the external effect held back until the undo window closes?
- **Artifact**: a table: action, reversible (yes/no and how), asks first (yes/no), undo offered (yes/no and window), verdict.

### 7. Edge states as polished as the main state

Every state a screen can be in is designed, not left to a default.

- **Applies when** the target shows data that can be missing, slow, wrong, partial, or forbidden.
- **Collect** a screenshot of each state that can occur: loading, empty for a first-time user, empty because of a filter or search, error, partial (some parts failed), long text and many items, slow network, offline, no permission.
- **Judge**:
  - Does each state say what it is and what the user can do next? An empty list for a new user teaches the first action; an empty search says what to change.
  - Does an error say what happened in the user's terms, keep their input, and offer the next step?
  - Do long names, large counts, and many items keep the layout intact?
  - A blank area, a raw error, an endless spinner, or a layout that breaks is a finding.
- **Artifact**: the state list with a screenshot or `not reachable: <why>` for each.

### 8. Context awareness

The interface uses what it already knows instead of asking again.

- **Applies when** the target asks the user for input, or opens from somewhere that already has a selection, a project, or a person in view.
- **Collect** every field or choice the user fills in, and what the screen already knew at that moment: the current project, the selected items, the signed-in user, recent choices, where they came from.
- **Judge**: a field the screen could have filled, a choice it could have preselected, or a step that asks for something already on screen is a finding. A default must be the likely choice and easy to change; a guess that is often wrong costs more than an empty field.
- **Artifact**: a table: field or choice, what the screen knew, used (yes/no).

### 9. Intent-driven

The interface is organised around what people want to get done, not around how the system stores it.

- **Applies when** the target adds an entry point, a navigation item, a settings page, or a multi-step flow.
- **Collect** the user's goal in their words (from the request, product doc, or support questions) and the action path that reaches it, counting screens and steps.
- **Judge**:
  - Are entry points named for goals ("Invite a teammate") or for data and system parts ("Members table", "Roles config")?
  - Does reaching the goal take the user through the system's internal order (create the record, then the link, then the permission) when one action could do it?
  - Count the steps. Each step the goal does not need is a finding.
- **Artifact**: the goal, the current action path with its step count, and the shortest path the system could support.

### 10. Spacing shows structure

Distance tells the user what belongs together. Every gap comes from one product-wide scale in multiples of 4, through a token chosen by how the elements relate.

- **Applies when** the target adds or changes a layout, or places elements next to or inside each other.
- **Collect**:
  - The repo's spacing scale and tokens: CSS variables, the Tailwind theme, `DESIGN.md`. A scale the repo already has is the scale to use.
  - The relationship tree of the screen, drawn from meaning, not from the DOM: page, sections, groups, items, parts of an item.
  - The rendered distance at each level of that tree, measured in the browser between visible edges. Margins, padding, and line height add up, so the class name alone does not give it.
- **Judge** the distances against the tree, using the Gestalt principles:
  - **Proximity**: is each gap larger than every gap nested inside it? Equal gaps at two levels, or a label as close to the field above as to its own, make the user guess the grouping. `better-layout` gives the starting ratio (between groups at least twice within) and the grouping recipes.
  - **Common region**: is a container's padding at least the gap between the things in it, so the contents read as one unit?
  - **Similarity**: does the same relationship get the same token everywhere in the product? Two lists of the same kind with different row gaps read as two different things.
  - **Continuity**: do siblings share an edge, with one step of indent per level of nesting?
  - Is the token named for the relationship (within an item, between items, between groups, between sections) or mapped to one in the design system? A raw pixel value, or a step picked by eye, is what drifts.
  - Off-scale values that are right: hairlines and borders, and an optical correction with its reason stated. An off-scale value that misleads nobody goes in the artifact, not in the findings.

  In a repo with no scale, design work defines one: the few steps the relationship tree needs, each with its relationship. A change to a single screen uses the values already around it and reports the missing scale under **Outside the standards**.
- **Artifact**: the spacing table, outermost level first: relationship, the elements, token, rendered px, larger than the level inside it (yes/no).
