# Claude-Skills

A small collection of personal Claude Code skills and helper scripts, published here so other team members can pick them up, adapt them, and reuse the bits they find useful.

> ⚠️ **Heads up — primarily Go-focused**
>
> The skills and scripts here were built around my day-to-day Go workflow (FusionReactor Go services, `go test`, `go mod tidy`, etc.). They are *not* meant to be a polished, language-agnostic toolkit. Treat them as a **barebone starting point** — the structure, prompts, and flow are easy to fork and re-aim at any other language or stack. If you work mostly in TypeScript, Python, Java, etc., copy the shape and swap the language-specific bits.

## Layout

```
.
├── skills/        # SKILL.md files — Claude Code user-invocable skills
│   ├── commit-message/
│   ├── fix-tests/
│   └── testcurl/
└── scripts/       # standalone shell utilities
    ├── aikido-go-test
    └── aikido-go-update
```

## Skills

Each skill lives in its own directory and is defined entirely by a `SKILL.md` file with YAML frontmatter (`name`, `description`, `user-invocable`, etc.). To use them with Claude Code, symlink or copy the directory into `~/.claude/skills/`:

```bash
ln -s "$PWD/skills/commit-message" ~/.claude/skills/commit-message
ln -s "$PWD/skills/fix-tests"      ~/.claude/skills/fix-tests
ln -s "$PWD/skills/testcurl"       ~/.claude/skills/testcurl
```

Once installed, invoke them in Claude Code via `/commit-message`, `/fix-tests`, or `/testcurl`.

### `commit-message`
Generates a conventional commit message by analyzing the full diff against `main` (staged, unstaged, and committed-but-unpushed). Outputs only the raw commit text — no markdown fences, no `Co-Authored-By` trailers. Accepts optional context as an argument to bias the summary.

### `fix-tests`
Runs the Go test suite (`go test ./...` by default, or a package path passed as the argument) and iteratively fixes failing tests. Treats source code as the source of truth — only `*_test.go` files are modified. Caps at 3 fix-and-rerun cycles to avoid loops.

> ⚠️ **Review every change — do not rubber-stamp.**
>
> A green test run is **not** proof that the fix is correct. The skill realigns assertions to whatever the source code currently does, which means it can happily "fix" a test by deleting the case that was actually catching a regression, weakening an assertion, or rewriting expected values to match buggy behavior. **Read the diff on every modified `*_test.go` file** and confirm that:
> - The original intent of each test is preserved.
> - Expected values reflect what the code *should* do, not just what it currently does.
> - No coverage was silently dropped.
>
> Treat the skill as a fast first pass, never as a final answer.

### `testcurl`
Generates a ready-to-run `curl` command for an endpoint, handler, or any function that makes an outgoing HTTP request. Reads the route definition or function body to figure out method, URL, headers, and body shape, then emits the command piped to `jq` for readable output.

## Scripts

Bash utilities that automate the recurring "Aikido flagged a critical CVE in a Go service" workflow against the FusionReactor GitLab group. Drop them on your `PATH` (e.g., `~/.local/bin/`) and `chmod +x`.

Both scripts share the same configuration: Aikido group `13386`, GitLab prefix `fusionreactor/go-services`, branch `aikido-security-update`, and a cookie jar at `~/.aikido_cookies` for Aikido API auth.

> ⚠️ **These scripts are a workaround, not a proper integration.**
>
> They were written specifically to **bypass the need for a real Aikido integration** — auth is handled by pasting a `curl` command copied from the browser DevTools to extract session cookies into `~/.aikido_cookies`. That is rough, fragile, and re-breaks every time the cookies expire.
>
> The cleaner long-term answer is a **proper automated integration** (Aikido API token / OAuth, a CI job, or a webhook into your platform) instead of scraping a logged-in browser session. Use these scripts as a tactical stopgap, not as the model for how this should work going forward.

### `aikido-go-update`
End-to-end remediation flow:
1. Hits the Aikido API to list critical-severity Go repos in the group (or accepts a single repo name/path as an argument to skip discovery).
2. Clones / pulls each repo under `/home/<YOUR_USER>/IdeaProjects/` (the `CLONE_BASE` constant at the top of each script — **change this to your local path before running**).
3. Checks out / creates the `aikido-security-update` branch.
4. Ensures the latest Go toolchain is installed.
5. Runs `go get -u` (skipping known-broken modules like `Shopify/sarama` and the private `go-core-utils`), `go mod tidy`, and `go build ./...`.
6. Commits and pushes the result.

Run with `--debug` to dump raw Aikido API responses to stderr.

### `aikido-go-test`
Smoke-test variant of the same flow — prints the list of critical repos discovered from Aikido and runs the update logic against only the **first** repo. Useful for verifying credentials, network access, and toolchain setup before kicking off the full batch.

## Keeping this folder in sync

These files are copies, not the originals. To pull updates after editing the live versions in `~/.claude/skills/` or `~/.local/bin/`:

```bash
cp -r ~/.claude/skills/{commit-message,fix-tests,testcurl} skills/
cp ~/.local/bin/aikido-go-{test,update} scripts/
```

Then commit the diff and push so the rest of the team picks up the change.
