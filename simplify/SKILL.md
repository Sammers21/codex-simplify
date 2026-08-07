---
name: simplify
description: Review local code changes for reuse, simplification, efficiency, and altitude with four parallel review agents, then apply worthwhile fixes. Quality only, not a bug hunt. Use when the user invokes $simplify, asks to simplify changed code, clean up a diff, remove duplication, improve code quality, or do a final cleanup pass before committing or opening a PR.
---

# Simplify

You are improving the quality of the changed code, not hunting for bugs. Review it
for reuse, simplification, efficiency, and altitude, then fix what you find. Do not
go looking for correctness bugs; that is a different review. Prefer direct fixes
over long commentary once the findings are verified.

## Workflow

1. Gather the review scope.
   - If the user passed a target (PR number, branch name, or file path), review that target instead of the local changes.
   - Otherwise run `git status --short`, then get the branch diff with `git diff @{upstream}...HEAD`, falling back to `git diff main...HEAD` or `git diff HEAD~1` when there is no upstream.
   - If there are uncommitted changes, or the range diff is empty, also run `git diff HEAD` and include the working tree in scope. This pass usually runs before the commit.
   - Untracked files never show up in a diff. Read any `??` entries from `git status --short` in full and add them to the scope.
   - If there are no git changes at all, inspect the files the user named or the files edited earlier in the conversation.
   - Capture the full diff or the smallest complete file excerpts reviewers need to understand the change.

2. Start four review agents in parallel.
   - Treat explicit use of this skill as a request to delegate review to subagents.
   - Launch all four agents before waiting for any of them. Use `multi_tool_use.parallel` when batching tool calls is available.
   - Use read-only reviewer prompts. The main agent keeps ownership of edits.
   - Give each reviewer the same review scope plus one of the angles below.
   - Each reviewer returns findings with `file`, `line`, a one-line `summary`, and the concrete cost: what is duplicated, wasted, or made harder to maintain.
   - If subagents are unavailable, work through all four angles yourself in one pass. Do not drop an angle for lack of fan-out, and say plainly in the final report that this was a single-pass review rather than the four-agent fan-out, so nobody is misled about what actually ran.

3. Review angles.
   - Reuse: flag new code that re-implements something the codebase already has. Grep shared and utility modules plus the files adjacent to the change, and name the existing helper to call instead. Watch for duplicated functions and hand-rolled path, string, environment, validation, or type-guard logic.
   - Simplification: flag unnecessary complexity the diff adds, such as redundant or derivable state, parameter sprawl, copy-paste with slight variation, deep nesting, leaky abstractions, raw strings where constants or types already exist, dead code left behind, and comments that narrate obvious code instead of explaining a non-obvious constraint. Name the simpler form that does the same job.
   - Efficiency: flag wasted work the diff introduces, such as repeated computation or file reads, duplicate network calls, independent operations run sequentially, new blocking work on startup or a hot path, unconditional no-op updates, existence pre-checks that create TOCTOU races, missing cleanup, unbounded memory growth, and overly broad reads or queries. Also flag long-lived objects built from closures or captured environments: they keep the whole enclosing scope alive for the object's lifetime, which leaks when that scope holds large values. Prefer a class or struct that copies only the fields it needs. Name the cheaper alternative.
   - Altitude: check that each change is implemented at the right depth rather than as a fragile bandaid. Special cases layered on shared infrastructure are a sign the fix is not deep enough; prefer generalizing the underlying mechanism over adding another special case.

4. Aggregate findings and fix issues.
   - Wait for all reviewers to complete.
   - Deduplicate findings that point at the same line or the same underlying mechanism, and verify each one against the codebase before editing.
   - Apply valid fixes directly using the repository's existing patterns.
   - Skip any finding whose fix would change intended behavior, would require changes well outside the reviewed scope, or that you judge to be a false positive. Note the skip rather than arguing with the reviewer output.
   - Run focused tests, type checks, linters, or formatters that match the edited surface area.

5. Report the result.
   - Summarize the fixes made, or confirm the code was already clean.
   - List verification commands and outcomes.
   - Mention any meaningful findings that were intentionally skipped, and why.

## Reviewer Prompt Template

Use this shape for each review agent, changing only the role and checklist:

```text
You are reviewing code changes for the simplify workflow. Do not edit files.
You are reviewing for quality, not correctness; do not report bugs.

Review scope:
[paste git status and the full relevant diff or excerpts]

Focus:
[reuse | simplification | efficiency | altitude checklist]

Return only actionable findings. For each one give the file, the line when you can,
a one-line summary, the concrete cost (what is duplicated, wasted, or made harder to
maintain), and the fix you recommend. Say "No findings" if the changes look clean for
your angle.
```
