---
name: simplify
description: Review local code changes for reuse, quality, and efficiency with three parallel review agents, then apply worthwhile fixes. Use when the user invokes $simplify, asks to simplify changed code, clean up a diff, remove duplication, improve code quality, or do a final cleanup pass before committing or opening a PR.
---

# Simplify

Use this skill to run a focused cleanup pass over local changes. Prefer direct fixes over long commentary once the findings are verified.

## Workflow

1. Identify the review scope.
   - Run `git status --short`.
   - If there are staged changes, inspect both `git diff --cached` and `git diff`.
   - If there are only unstaged changes, inspect `git diff`.
   - If there are no git changes, inspect the files the user named or the files edited earlier in the conversation.
   - Capture the full diff or the smallest complete file excerpts needed for reviewers to understand the changes.

2. Start three review agents in parallel.
   - Treat explicit use of this skill as a request to delegate review to subagents.
   - Launch all three agents before waiting for any of them. Use `multi_tool_use.parallel` when batching tool calls is available.
   - Use read-only reviewer prompts. The main agent keeps ownership of edits.
   - Give each reviewer the same review scope plus one of the focus areas below.
   - If subagents are unavailable, run all three review tracks locally and state that fallback in the final response.

3. Review focus areas.
   - Code reuse: find existing helpers, utilities, adjacent patterns, shared modules, constants, types, or components that should replace newly added logic. Flag duplicated functions and hand-rolled path, string, environment, validation, or type-guard logic.
   - Code quality: look for redundant state, derived values stored as state, parameter sprawl, near-copy-paste, leaky abstractions, raw strings where constants or types already exist, needless JSX or layout wrappers, and comments that narrate obvious code instead of explaining non-obvious constraints.
   - Efficiency: look for repeated work, unnecessary file reads, duplicate network or API calls, sequential independent operations, new hot-path blocking work, unconditional no-op updates, existence pre-checks that create TOCTOU races, missing cleanup, unbounded memory growth, and overly broad reads or queries.

4. Aggregate findings and fix issues.
   - Wait for all reviewers to complete.
   - Deduplicate findings and verify each one against the codebase before editing.
   - Apply valid fixes directly using the repository's existing patterns.
   - Skip false positives or changes that are not worth the risk; do not spend time arguing with reviewer output.
   - Run focused tests, type checks, linters, or formatters that match the edited surface area.

5. Report the result.
   - Summarize the fixes made.
   - List verification commands and outcomes.
   - Mention any meaningful findings that were intentionally skipped.

## Reviewer Prompt Template

Use this shape for each review agent, changing only the role and checklist:

```text
You are reviewing local code changes for the simplify workflow. Do not edit files.

Review scope:
[paste git status and the full relevant diff or excerpts]

Focus:
[code reuse | code quality | efficiency checklist]

Return only actionable findings. Include file paths, line references when possible, why the issue matters, and the concrete fix you recommend. Say "No findings" if the changes look clean for your focus area.
```
