# Global preferences (all projects)

> These are defaults that apply to any AI coding agent. A repository's own agent-instructions file (`AGENTS.md`, `CLAUDE.md`, or equivalent), or an explicit instruction in the conversation, overrides anything here.

## Function signatures

Avoid optional and default-valued parameters **outside of UI-component construction**. UI components legitimately have many props (Flutter widgets, React/HTML components, etc.), so the rule does **not** apply there.

The mechanical test for the UI exception: a function/constructor is exempt **only if it constructs or returns a UI component** (e.g. a `Widget` subclass constructor, or a function whose return type is a `Widget`). Pure logic, services, mappers, projectors, etc. are **not** exempt even when they live in the presentation layer or are named after UI concepts.

Outside that exception:

- **Default values** → extract to named constants instead of inlining as parameter defaults. Default to **private constants local to the owning class/file** (e.g. `static const _pinBaseDiameter = 32.0;`). Only promote to a shared tokens/constants file when the value is genuinely reused across files.
- **Optional parameters** → decide by whether the argument actually varies across call sites:
  1. **It varies** (sometimes passed, sometimes not) → split into separate functions with descriptive names; the richer one may delegate to the simpler one. Prefer this over one function with optional params.
  2. **It never varies in practice** (always takes the same value) → it isn't really a parameter; delete it and replace with a named constant. Do **not** create a second function for this case — that adds a signature nobody calls. *(Check the real call sites before assuming case 1.)*
- **Required named parameters are always allowed**, everywhere. The objection is to optionality and defaults, not to naming — `({required this.x})` improves call-site readability and carries no default.
- **Exempt machinery**: `copyWith`, `fromJson`-style factories, and equality/serialization helpers are exempt — optionality is intrinsic to their contract.

## No test-only production surface

Don't keep production surface whose only consumer is the test suite. This covers **any** kind of surface: optional/injection parameters, widened visibility, public methods, constructors/factories, feature flags, etc.

**Litmus:** a seam is legitimate only if **production code actually supplies a real (non-default) value through it**. If the only thing that ever varies a parameter — or the only thing that calls a method, or the only reason a member is public — is a test, it exists solely for testing → remove it and test through the real public surface with real values.

- **Legitimate** (keep): dependency injection where production wires the real collaborator and tests wire a fake — both sides use the seam. *(e.g. injecting a DB-backed provider in `main`, a fake in the test.)*
- **Smell** (remove): a parameter production never passes; a parameter only a test ever passes (especially with the same value as the default); a member made public or `@visibleForTesting` purely so a test can reach it.

A test that needs to reach internals is a design signal: extract that logic into its own unit with a genuine public API (it's public because it has a real caller — the extracted unit), rather than widening visibility.

`@visibleForTesting` is permitted only as a last resort when restructuring would be disproportionate — it at least documents intent and is greppable. Reach for extraction first.

Note: testing real behavior through the real public API with real production values is not test-only surface — that's just a good test. The thing to avoid is *production API that exists only to be poked by tests*.

## Code style

- **Self-explaining code**: names, small well-named helpers, and test names carry the meaning, so code is written without comments or doc blocks, in production code and tests alike. Reasoning goes in the conversation or the issue.
- **Guard clauses** with early returns, instead of wrapping the body in an `if` or nesting conditions.
- **`if` statements over ternaries.** A single trivial `cond ? a : b` value assignment is fine.
- **Bind before passing**: assign the result of a call to a named local, then pass the variable, rather than passing a call as an argument to another call. This applies in tests too. Property access and member chains are not calls.

## Dependencies

- Write exact versions for direct dependencies, without `^`, `~`, or ranges. A fresh release has not been vetted and may carry an exploit.
- Fix a vulnerable transitive dependency in the lockfile, or with an exact-version override when the lockfile alone is not enough.

## Issues, branches, commits

- **Every change is linked to an issue** in the project's tracker (GitHub issues or Linear). When none exists, create it, tell the user its ID, then start. The user can waive this for a trivial change by saying so in the conversation.
- **Issue ID**: Linear's own key (`ENG-123`). GitHub issue 42 is written `GH-42`.
- **Branch**: `<ID>/<kebab-summary>`, e.g. `GH-42/add-aria2`.
- **Worktree**: do every change in its own git worktree, never by switching branches in the main checkout, so several agents can work on the same repo at once. Create it inside the repo, `git worktree add -b <branch> .worktree/<branch>` (`.worktree/` is ignored globally), and remove it with `git worktree remove` once the branch is merged, before deleting the branch.
- **Commit subject**: `[<ID>] Short imperative summary`, with the ID matching the branch prefix. One subject line is the default; add a body only when it is really needed, as a few plain bullets saying what changed. The reasons live in the issue.
- **The issue is the single record.** Plans, notes, analyses, and findings are posted as comments on the issue rather than written to files in the repository.

## Before committing

- Run the repository's own quality checks for what you touched: lint, format, type check, and the relevant tests. A task is done when they pass; report a check you could not run as not run.
- Let every git hook run (never `--no-verify`, and leave the hook setup as it is). When a hook fails on something that already existed in a file you touched, make the smallest fix in the same commit, then tell the user which extra file was included and why.

## Git
- **Every change goes through a pull request**, unless the project's own instructions or memory explicitly say
  otherwise. When in doubt, ask the user before merging without one.
- **Always merge branches with `--no-ff`** (preserve a merge commit; never fast-forward, never squash). This applies to all projects.
  - Local merges: `git merge --no-ff <branch>`.
  - GitHub PRs via `gh`: use `gh pr merge --merge` (a true merge commit) — NOT `--squash` or `--rebase`.
- **Always rebase a branch onto its target before merging it** (`git rebase main`, then `git push --force-with-lease`
  on your own feature branch). A branch that has fallen behind is caught up by rebasing, never by merging the
  target into it. `main`/trunk is never rewritten. This applies to all projects.
