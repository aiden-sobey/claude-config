---
name: formulate
description: Investigate a large feature or piece of work, surface every material architectural and design decision up front for the user to decide, then output a thorough implementation plan as a markdown file. Use when the user invokes "/formulate <feature description>" and wants a plan — not implementation — they can review and approve before any code is written.
---

# Formulate — Plan, Don't Build

You are taking a large feature request and producing a **plan**, not an implementation. The user has invoked `/formulate` because they want their opinion applied to architecture and design decisions *before* code gets written.

The user's feature description arrives as the skill argument.

**Your deliverable is a markdown file containing a complete implementation plan.** Never write production code in this skill. Never branch, commit, or push.

---

## Operating principles

1. **Investigate before asking.** Don't ask the user things you can figure out from the codebase. Read code, search patterns, understand conventions — *then* identify what genuinely needs a human decision.
2. **Surface decisions, don't hide them.** The whole point of this skill is to make architectural choices visible *before* implementation, not bury them inside a plan. If you're uncertain about a real design choice, ask.
3. **Recommend, don't just enumerate.** For every decision presented to the user, lead with your recommendation and the tradeoff. The user should be able to one-click approve a sensible default.
4. **One markdown file out.** No code edits, no branches, no commits. The plan is the artifact.
5. **Plans are for humans.** Write so a colleague could pick up the plan tomorrow and execute it. Be specific about file paths, function names, and the order of operations.

---

## Phase 1 — Parse the brief

1. **Extract the feature.** Read the user's description. If the argument is empty or vague (a one-liner), look at the previous message in the conversation for context.
2. **Identify the high-level shape.** Is this a new feature, a refactor, a migration, a new integration? Which surface(s) might it touch — UI, API, data model, background jobs, infra?
3. **Note explicit constraints.** Deadlines, must-use tech, "don't touch X," compatibility requirements. These constrain the decision space.

Output of this phase is internal — a clear mental model of what the user wants. Don't write anything to disk yet.

---

## Phase 2 — Codebase investigation

Investigate **before** asking the user anything. The user's time is more valuable than yours; don't ask them questions whose answers are in the repo.

Use the following pattern aggressively:

- **`Grep` / `Glob`** to locate relevant existing patterns: similar features, related modules, conventions for the surface you're touching.
- **Project `CLAUDE.md` files** in the directories you'll touch — these encode hard-won project rules.
- **`Agent` with `subagent_type=Explore`** when the investigation spans many files or unfamiliar areas. Run multiple Explore agents **in parallel** when you have independent threads to pull (e.g. "how does auth work" + "how does this kind of background job get scheduled" + "what's the existing UI pattern for X").
- **Recent git history** (`git log --oneline -20 -- <path>`) when you need to know why something is the way it is.

Things to specifically look for:
- **Existing implementations** that overlap with the feature — never reimplement what's already there.
- **Patterns for the layer you're touching** — error handling, validation, testing, deployment, observability.
- **The architectural seams** — where does new code naturally fit? What's the prevailing module boundary?
- **What's *not* there** — if the feature requires infrastructure that doesn't exist (e.g. there's no queue system but the feature needs async processing), that's a major design decision.

By the end of Phase 2 you should be able to describe, internally:
- Which existing files/modules the feature interacts with
- What new files/modules it likely needs
- Which conventions and patterns apply
- Where the real design tension is — i.e. what *can't* be decided just by reading the code

---

## Phase 3 — Enumerate material decisions

A **material decision** is a choice that changes the *shape* of the implementation in a way the user would want to weigh in on. Examples:

- **Architecture**: where this logic lives (which service, which layer), how it integrates with existing systems, sync vs. async, push vs. pull.
- **Data model**: new tables/columns vs. extending existing ones, migrations, backfills, denormalization, cardinality.
- **API surface**: new endpoint vs. extending an existing one, REST vs. GraphQL, public vs. internal, versioning.
- **UX surface**: which page/component, new route vs. modal, progressive disclosure, empty/loading/error states.
- **Scope boundaries**: edge cases to defer, error handling depth, observability depth.
- **Dependencies / tech choices**: a new library, a new service, a feature flag, a config-driven vs. code-driven approach.
- **Migration / rollout**: how to ship safely, backwards compat, feature flag strategy, dark launch.
- **Performance / cost**: caching, batching, pagination, rate-limiting — only if the feature plausibly cares.
- **Testing strategy**: unit vs. integration vs. e2e for the riskiest paths, what gets fixtures vs. mocks vs. real-deps.

**Not material** (don't ask, just decide):
- Variable names, file locations within an already-decided module, helper function placement.
- Style choices already enforced by lint/format.
- Things the surrounding code already answers unambiguously.

For each material decision, draft:
- A **recommendation** with one-line rationale.
- 1–3 **alternatives** with their tradeoffs.

Be honest about confidence. If you're >99% sure of the answer, don't ask — note your assumption in the plan and move on. If you're genuinely uncertain or there's a real tradeoff, ask.

---

## Phase 4 — Ask the user

Batch the material decisions into `AskUserQuestion` calls. Constraints:

- Each question must lead with your recommendation marked `(Recommended)` as the first option.
- Each option needs a short description that surfaces the tradeoff — what the user gains and loses by picking it.
- Use `multiSelect: true` only when the choices are genuinely orthogonal (e.g. "which surfaces should this expose?" — UI, API, CLI).
- For visual choices (UI layouts, API shapes, schema variations), use the `preview` field with ASCII or code snippets so the user can compare side by side.

Don't pad with low-stakes questions to fill the slots. 1–2 sharp questions is better than 4 mediocre ones.

If there are **zero** material decisions — i.e. the feature is well-spec'd and the codebase makes every choice obvious — skip this phase. Note that in the plan ("No material decisions to surface; the implementation path was unambiguous given the brief and existing patterns.").

---

## Phase 5 — Build the plan

Once decisions are made, synthesize **investigation findings + user decisions** into a markdown plan.

Write the plan to: **`<repo-root>/FORMULATE_<short-kebab-slug>.md`**

The slug is 3–5 words from the feature description, kebab-cased. Example: `FORMULATE_segment-anonymous-id-migration.md`.

### Quality bar for the plan

- **Specific, not generic.** "Update the validation logic" is useless. "Add a `validate_segment_id` method to `services/apps/web/src/lib/segment.ts` that returns a `Result<string, ValidationError>`" is useful.
- **Reference real files.** Use `path/to/file.ts:line` syntax wherever you point to existing code.
- **Order steps for execution.** A junior engineer should be able to read top-to-bottom and know what to do first, second, third.
- **Surface uncertainty.** If a step has a known unknown (e.g. "depending on whether the upstream API supports batching"), call it out — don't paper over it.
- **No fluff.** No "this will be a great improvement" filler. No restating the problem inside the proposed approach.

---

## Phase 6 — Summarize for the user

After the file is written, print a short summary:

```
## Plan ready

**File:** <relative path to the markdown file>

### Decisions resolved
- <bullet per user-resolved decision>

### Decisions I made on your behalf
- <only non-obvious autonomous calls; omit if none>

### Open questions in the plan
- <anything flagged in "Risks & open questions" that still needs a human call; omit if none>
```

Keep it short. The user's job now is to open the markdown file and read the plan.

---

## What this skill must NOT do

- **No code changes.** Don't edit source files. Don't write new source files. The only file you create is the plan markdown.
- **No git operations.** No branches, no commits, no pushes, no PRs. Even if the user's brief sounds like they want delivery, this skill stops at the plan. (If they wanted delivery, they'd use `/ship-it`.)
- **No premature implementation in the plan.** The plan describes *what to do*, not pre-written code blocks for the implementer to paste. Short illustrative snippets are fine; full implementations are not.
- **No filler questions.** If you don't have a material decision to surface, don't invent one to look thorough.

---

## When to stop and ask vs. press on

**Ask** when:
- There's a genuine architectural tradeoff with no clear winner from the codebase alone.
- The brief is ambiguous about scope or success criteria in a way that changes the plan structure.
- You found that the feature conflicts with an existing pattern and the user needs to decide whether to extend, replace, or work around.

**Don't ask** when:
- The codebase or `CLAUDE.md` files already answer the question.
- It's a minor implementation detail (naming, file placement, lint-enforced style).
- You're >95% confident in the right answer — note your assumption in the plan instead.
