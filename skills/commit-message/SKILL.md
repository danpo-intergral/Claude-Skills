---
name: commit-message
description: Generate a conventional commit message by analyzing git diff against main. Use when the user asks for a commit message, wants to commit, or says "create a commit message".
disable-model-invocation: true
user-invocable: true
argument-hint: "[optional context or message]"
---

Generate a conventional commit message for the current changes.

## Steps

1. Run these git commands in parallel to get a complete picture of all changes across the whole project (ignore any IDE-open file context — only use git output):
   - `git diff main...HEAD` — all changes vs main branch
   - `git diff` — unstaged changes
   - `git diff --cached` — staged changes
   - `git status` — overview of changed files
   - `git log main..HEAD --oneline` — commits ahead of main (if any)

2. Analyze ALL changed files from the git output — every file in the diff must be accounted for:
   - What each file was modified for and why
   - What functionality was added, changed, or removed across the whole changeset
   - The overall intent/theme of the changes
   - Do not focus only on the most recently touched file or the last conversation turn

3. If the user provided additional context in `$ARGUMENTS`, factor that into the message as the primary intent.

4. Write a conventional commit message following this format:

```
<type>(<optional scope>): <short summary>

<optional body — bullet points of key changes>
```

### Conventional commit types
- `feat` — new feature
- `fix` — bug fix
- `refactor` — code change that doesn't add a feature or fix a bug
- `chore` — maintenance, deps, config, tooling
- `docs` — documentation only
- `test` — adding or updating tests
- `perf` — performance improvement
- `ci` — CI/CD changes

### Rules
- Summary line: max 72 characters, imperative mood, no period
- Scope: use the main area affected (e.g. `handlers`, `sqs`, `salesforce`)
- Body: include a bullet point for each meaningfully distinct change — one per file or logical group; don't collapse unrelated changes into a single vague line
- Pick the single most important type if changes span multiple types
- Do NOT add `Co-Authored-By` or any trailer lines

## Output

Print only the final commit message — no explanations, no markdown fences, no preamble. Just the raw commit message text ready to copy.
