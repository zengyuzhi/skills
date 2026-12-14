---
name: engineering-standards
description: Structural standards for design, implementation, testing, review, and audit - axiomatic design matrix, dependency direction, deep modules, bounded contexts, illegal states unrepresentable, state machines, functional core, contracts, property-based tests, architecture rules in CI, failure paths and recovery. Manual invocation only.
argument-hint: "phase + target, e.g. \"design card notifications\", \"review this payment change\", or \"audit the billing module\""
disable-model-invocation: true
---

# Engineering Standards

Eleven standards for structure: how modules are split, which way dependencies point, how state is represented, how failure is recovered, how correctness is shown. Each standard is a procedure: when it applies, what to collect from the code, how to judge it, and the **artifact** to show. Naming, performance, and one-off edge-case bugs are out of scope; tests, linters, and the repo's own rules cover those.

## Steps

1. **Pick the phase.** If the argument names design, implementation, testing, review, or audit, use it. Otherwise judge from what is in hand: no code yet is design, code being written is implementation, a change to look at is review, the long-term health of existing code with no change in hand is audit.

2. **Scope the target, then read one hop out.**
   - Name the target. Review and implementation: the changed files (`git diff --name-only`, or the commit, PR, or paths given). Design: the requirement, plus the existing code that already does the nearest thing; find it by following where the data lands (the table written, the external call made, the message sent). Testing: the changed public functions and the tests that already cover them. Audit: the module or directory named, and its history (`git log`) and CI config.
   - For every module in the target, open who calls it and what it calls. Use the repo's code graph or dependency tool when it has one; otherwise `rg` the package path or symbol name.
   - Read the repo's rule files that exist: `AGENTS.md`, `CODE_STRATEGIES.md`, `CODE_CONVENTIONS.md`, `TESTING.md`. Where one conflicts with this skill, follow the repo.

   Done when you can list the target files and the neighbors you opened.

3. **Run every standard the phase lists**, in order. For each one, test **Applies when** against the target and name what triggered it, or say nothing did. Then **Collect**, **Judge**, and show the **Artifact**.
   - Every X, edge, state, and clause in an artifact, and every finding, cites a `file:line` you opened in this run. In design, cite existing code where the plan relies on it and mark planned parts `planned`. Mark anything you could not open `unverified`.
   - Every finding names its **consequence**: what breaks, or which future change gets harder. A deviation with no consequence is not a finding.
   - When an artifact shows no problem, change nothing for that standard.
   - Collect only what the standards ask for. A finding belongs to the standard whose **Judge** produced it; a problem you happen to notice outside them goes in one closing line, **Outside the standards**, with its `file:line`.

4. **Act by phase.**
   - Design: change the design and redraw the artifact. When the design replaces existing code, start with the smallest slice that can be replaced on its own while keeping its contracts. Replace the whole only when its consumers and state are known, tests cover the contracts it must keep, and the rollback has been run.
   - Implementation: fix it in the change being written.
   - Testing: write the test and run it, following [`references/verification.md`](references/verification.md).
   - Review: report only.
   - Audit: report only. Deleting something, restoring a check, and doing nothing are valid recommendations; a new layer is not the default.

5. **Report** in this order:
   - **Conclusion**: one sentence.
   - **Target**: the files judged and the neighbors opened.
   - **Findings**, costliest to reverse first: standard number, claim, `file:line`, consequence.
   - **Artifacts**: one per applied standard.
   - **Not applicable**: each remaining standard with the reason in a phrase.
   - **Outside the standards**: one line, when there is something to put in it.

| Phase | Standards | Done when |
| --- | --- | --- |
| Design | 1–7, 11 | Every functional requirement maps to at least one module; the matrix shape is stated; every X above the diagonal has a moved boundary or a written reason to accept it; every object with a lifecycle has a state diagram and a state-by-event table; every plausible failure has a written behavior |
| Implementation | 3, 5, 7, 8, 11 | Code follows the types and interfaces the design set; the change adds no reverse dependency; every new state lives in a type or the state machine; I/O appears only in the shell; every retry or multi-step write has its control |
| Testing | 8, 9, 10, 11 | Every contract clause has a test or a written reason for none; every stated property has a test; every new or changed test was seen failing once; the tests ran and their output is in the report |
| Review | 1–11 | Each standard has an artifact or a named reason it does not apply; every changed file appears in at least one artifact or is named as outside all of them |
| Audit | 2, 4, 10, and the indicators in [`references/rot-audit.md`](references/rot-audit.md) | Every indicator has evidence from history or CI, a named source that was unavailable, or a reason to skip it; every finding names an owner or says there is none |

## Standards

### 1. Design matrix (axiomatic design)

Nam Pyo Suh's Independence Axiom: functional requirements FR = design matrix A × design parameters DP. The matrix shows whether one feature can change without moving another.

- **Applies when** the target adds or changes a feature, or touches two or more modules.
- **Collect** the FRs: behaviors a user can observe, 5 to 12, taken from entry points (routes, commands, tools, pages, scheduled jobs) and test names. Collect the DPs: the packages, services, or core classes behind them; one grain, coarser than functions and finer than "the backend". **Trace** each FR in the target from its entry point to where its data lands, and mark X for every DP on the path.
- **Judge** the shape after ordering FRs and DPs alike:
  - **Diagonal**: each DP serves one FR.
  - **Lower-triangular**: dependencies run one way; fixing DP1, then DP2, and so on satisfies every FR in turn. This is the target; shared storage, auth, and logging put a pure diagonal out of reach.
  - **Coupled**: some X stays above the diagonal under every ordering.

  A row with many X's is a feature scattered across modules. A column with many X's is a module doing too much. In review, the question is what the change adds: a new X above the diagonal, or one more X in a column that is already full.
- **Fix** coupling by moving the boundary first: extract the part both sides share into its own module and have both depend on it. Reach for an interface or an event only when the boundary will not move.
- **Artifact**: the matrix and its shape. Each X above the diagonal and each X the change adds carries its `file:line`.

```
                    DP1 storage   DP2 permissions   DP3 notifications
FR1 save a card         X
FR2 members only        X               X
FR3 change alerts       X                                  X
Shape: lower-triangular
```

### 2. Dependency direction (design structure matrix)

Standard 1 maps features to modules; this one maps modules to modules.

- **Applies when** the target adds a module, or adds or changes an import between modules.
- **Collect** both directions for each module in the target: what it imports, and who imports it (`rg` its package path). Tools: dependency-cruiser (JS/TS), pydeps (Python), `go list -deps`, cargo-modules (Rust), codegraph.
- **Judge**: does a new edge close a cycle, or point from a lower layer up to a higher one? Take the layers from the repo's architecture doc when it has one; the `clean-architecture` skill has the dependency rule.
- **Artifact**: the edge list, `a → b (file:line)`, new edges and cycles marked.

### 3. Deep modules

John Ousterhout, *A Philosophy of Software Design*: a small interface over a lot of behavior.

- **Applies when** the target adds or changes an exported function, type, or interface.
- **Collect** each new or changed exported symbol and its call sites.
- **Judge** each one: Does the body only forward its arguments to the next layer? Is it an interface with a single implementation? Is the interface as complex as what it hides? How many files must a reader open to follow the feature through it? A yes, or a high count, marks a shallow module: merge it into its caller or callee. A new module, layer, or noun names what it retires; one that retires nothing is net growth and needs a written reason. The `codebase-design` skill has the vocabulary and the deepening moves.
- **Artifact**: a table of the exported symbols: call-site count, verdict (deep, shallow, pass-through), and for each new one what it retires or "net growth".

### 4. Bounded contexts (DDD)

One word can mean different things in different modules: the user in auth, the user in billing. Each module then keeps its own model, and only data structures with named fields, or events, cross the boundary.

- **Applies when** a type or table in the target is read or written by more than one module.
- **Collect**, for each shared type or table, the fields each module reads and writes (`rg` the field and column names), and the source of truth for each fact: the table, service, or rule whose value wins.
- **Judge**: modules using disjoint, unrelated subsets of fields are two concepts under one name; so is a field added for one module that forces a change in another. A concept that means the same thing everywhere stays one shared model. A fact that two modules can each write through their own route, with no rule for which value wins, is **duplicate truth**. A cache or generated copy changes only through its source. Being able to write a field does not make a module its owner. The `domain-modeling` skill covers the glossary and ADRs.
- **Artifact**: a field-use table, type × module, each cell R, W, or RW, with the source of truth marked.

### 5. Make illegal states unrepresentable; parse, don't validate

- **Applies when** the target adds or changes a struct, an enum, a status or mode field, a nullable column, or the decoding of input.
- **Collect** the type definitions, the column types and constraints in the migration, and every place the fields are set.
- **Judge**:
  - Try to write down one value the types and constraints allow that the business says is impossible, such as `{isLoading: true, error: set}` or a mode column holding a string outside the enum. Each such value is a finding. The fix is a discriminated union (a tagged union, an enum with data), or a constraint: `{isLoading, data, error}` becomes `Loading | Success(data) | Failure(error)`. A screen's view state is one such union, with a variant for every state it can show (empty, error, partial); `interface-standards` 7 judges how each looks.
  - Find where raw input (request, config, database row) becomes a typed value. It should happen once, at the entry point, into a type that carries its constraints. A null check or re-validation further inside is a finding.
- **Artifact**: each type as written, with the impossible value it allows or "none constructible".

### 6. State machines

- **Applies when** the target has a status, state, mode, or phase field, or booleans that change over an object's lifetime: an order, a task, an agent loop, a multi-step form, an optimistic UI update (pending, confirmed, rolled back).
- **Collect** every assignment to the field and every branch on it (`rg` the field name and its constants).
- **Judge** the transition table built from those assignments:
  - Can every state reach a terminal state?
  - Does every state have a written outcome for every event: transition, ignore, or error?
  - Does the code make a transition the design does not show, or the reverse?
  - Is the state one field, or is it assembled from several booleans?
- **Artifact**: a Mermaid `stateDiagram-v2` and a state-by-event table, each transition with its `file:line`. In design, draw both before code exists.

### 7. Functional core, imperative shell

Business rules are pure functions: the same input always gives the same output. All I/O lives in the **shell**, which fetches the data, calls the core, and writes the result.

- **Applies when** the target contains a business rule: a branch on domain values.
- **Collect**, for each changed function, the I/O inside it: database reads and writes, network calls, the clock, randomness, environment.
- **Judge**: a function that both decides a rule and performs I/O is mixed. Split it: the rule takes its data, the time, and the random value as arguments. The core passes when its tests need no mocks.
- **Artifact**: the changed functions, each marked core, shell, or mixed.

### 8. Contracts

- **Applies when** the target adds or changes a public function, endpoint, tool, or message.
- **Collect** its signature, doc comment, entry validation, existing tests, and its consumers (`rg` the name, route, or message type).
- **Grade** each changed surface by its promise. Use the repo's own categories when it has them; otherwise, from heaviest to lightest:
  - public API or persisted schema: list the consumers and the stored data, and give a version, a migration, or a cutover;
  - interface between modules: name its owner and consumers, and change them together;
  - module-private code and wiring: reshape freely.

  What consumers rely on is a promise even when nobody wrote it down: error text, ordering, timing. A clean break, with no version or migration, needs every consumer and the stored data listed, the old entry point removed, and a way back. Changing a heavier surface with none of these is a finding.
- **Judge**: write the three clause kinds, then locate what enforces each.
  - Preconditions: what the caller must guarantee.
  - Postconditions: what holds on return.
  - Invariants: what holds throughout.

  Types enforce what fits in them (standard 5); one assertion at the boundary enforces the rest; a test demonstrates each. A clause that nothing enforces is a gap.
- **Artifact**: each changed surface with its grade and consumers; then a table: clause, enforced by (`type`, `assertion`, or `test` with `file:line`), gap.

### 9. Property-based tests

A property is checked against many generated inputs.

- **Applies when** the target has code with a statable property. Look for encode/decode and serialize/parse pairs, normalizers, sort, merge, and dedupe routines, pure calculators, and operations meant to be safe to repeat.
- **Collect** those functions and the tests they already have.
- **Judge** which properties hold and whether a test checks each:
  - Round trip: `decode(encode(x)) == x`.
  - Invariant: after sorting, the length is unchanged and the order is non-decreasing.
  - Idempotence: `f(f(x)) == f(x)`.
  - Oracle: the new implementation matches a simple, slow one.

  Use the repo's framework when it has one (Hypothesis, fast-check, proptest, rapid); otherwise loop over random or exhaustive inputs inside an ordinary test. Code with no property to state gets concrete examples.
- **Artifact**: the property list: function, property, test `file:line` or gap.

### 10. Architecture rules in CI (fitness functions)

A boundary holds when CI checks it, as in "`domain/` must not import `infra/`".

- **Applies when** standard 1 or 2 found a broken boundary, reviews keep raising the same one, or the design sets a new one.
- **Collect** the import rules the repo already enforces: depguard in `.golangci.yml`, ESLint `no-restricted-imports`, import-linter, dependency-cruiser config, crate boundaries.
- **Judge**: does an existing rule cover the boundary? If none does, write the rule for the tool the repo already runs.
  - A rule counts only once it has failed on a planted violation. Plant one, see the check go red, and remove it.
  - Exception lists (baselines, allowlists, lint disables, skipped tests) only shrink. An added entry names its reason, owner, and removal condition; one without them is a finding.
  - Moving code out of a rule's scope changes the boundary; judge it as one.
- **Artifact**: the rule text, the config file it belongs in, and the planted violation with the output that failed.

### 11. Failure paths and recovery

Each part can pass its tests while the whole leaks on timeouts, retries, restarts, and replays, because tests rarely run those.

- **Applies when** the target makes a write or effect that crosses a process or service: network calls, queue messages, background jobs, multi-step writes, migrations, retries.
- **Collect** each such write or effect, and what the code does when it times out, runs twice, stops halfway, restarts, or races a second writer (`rg` retry, timeout, catch, transaction, and the job or message names).
- **Judge** each plausible outcome. It needs written behavior, or it is a gap. Mark each effect reversible, compensable, or irreversible; an irreversible one needs a control before it runs. Match the control to the failure:
  - runs twice: an idempotency key, a dedupe check, or a unique constraint;
  - commit result unknown, or a stale read: one authoritative status to check, and a reconcile step;
  - stopped halfway: a transaction, a resumable step, or a compensating action;
  - two writers or out of order: a version check, a lock, or a merge rule;
  - shown before the server confirms (an optimistic update), or offered with undo: a rollback when the server rejects, and any external effect (email, notification, webhook, payment) held until the undo window closes.

  A recovery is closed when it names what detects the failure, what action runs, what holds afterwards, and who is told when it does not converge. Skip outcomes the design cannot reach; a reversible, in-process choice needs no state machine.
- **Artifact**: a table: effect, failure, behavior with `file:line` or gap, control.
