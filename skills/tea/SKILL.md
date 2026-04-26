---
name: tea
description: >
  Interact with Forgejo and Gitea servers using the `tea` CLI tool. Use this skill whenever
  the user wants to work with a Forgejo or Gitea instance — investigating and replying to
  issues, drafting pull requests with iterative commit/push cycles, reviewing PRs with
  manual verification, resolving review comments with evidence, managing releases,
  repositories, labels, milestones, branches, notifications, organizations, or any other
  Gitea/Forgejo entity. Also trigger when the user asks to merge a PR, approve a review,
  manage organizations, or perform admin operations on a Gitea/Forgejo server. If the user
  mentions a self-hosted Git server that is not GitHub or GitLab, assume Forgejo/Gitea and
  use this skill.
---

# tea Skill

`tea` is the official CLI for Gitea, fully compatible with Forgejo. It reads context from the
git remote in `$PWD`, so most commands work without `--repo` when inside a cloned repository.

**Key principle — never poll.** Other users and agents may act on issues/PRs at any time.
After completing an action that requires a human or external response (posting a plan,
submitting a PR, requesting review), always yield the session and wait for the user to notify
you of new events. Do not call `tea` repeatedly to check for updates.

---

## Workflow 1: Issue Investigation → Plan → PR

### Step 1: Gather issue context

```bash
# Read the issue with all comments
tea issues 42 --comments

# Check linked PRs, labels, milestone for scope
tea issues list --keyword "related-term" --state all -o json | jq '.[] | {index,title,labels}'
```

**Always inspect the codebase**, not just the issue text. Clone or use an existing local clone
and read the relevant files. The issue description is the reporter's interpretation; the code
is the ground truth. Root causes found by reading code are almost always more precise than
hypotheses formed from issue text alone.

### Step 2: Ask clarifying questions (if needed)

Post a comment requesting missing information rather than guessing:

```bash
tea comment 42 "Thanks for the report. Could you share the output of X and confirm which version you are on?"
```

Yield after posting. Wait for the user to tell you a reply arrived before continuing.

### Step 3: Post your investigation findings and proposed plan

Once you have enough information, reply to the issue with:
- A concise summary of what you found
- Your proposed implementation plan (steps, files affected, approach chosen)
- Any open questions or risks

```bash
tea comment 42 "**Investigation findings**

Root cause: ...

**Proposed plan**
1. ...
2. ...

Tagging @maintainer for approval before I start."
```

Yield. Do not start writing code until a repo admin (or the user) explicitly confirms the
plan in a follow-up notification.

### Step 4: Start a feature branch and begin drafting

Only after confirmation:

```bash
git checkout -b fix/issue-42-short-description
```

Proceed to **Workflow 2**.

---

## Known tea limitations and workarounds

These are real quirks you will encounter — handle them without trial-and-error loops.

### `tea pulls edit` ignores `--repo` outside the repo's working directory

`tea pulls edit` always derives the target repo from the local git remote, not from `--repo`.
If you are not inside a clone of the target repo (e.g. you're in a different directory),
`tea pulls edit` will silently act on the wrong repo or fail.

**Workaround:** either `cd` into the repo clone first, or use the raw API:

```bash
# From anywhere, with explicit login
tea api PATCH /repos/owner/repo/pulls/7 \
  --login myforgejo \
  --input - <<'EOF'
{"title": "new title", "body": "new body"}
EOF
```

### `tea pulls reject` / `tea pulls approve` fail on your own PRs

Forgejo prevents the PR author from self-approving or self-rejecting. If you hit
`"poster of pr can't be reviewer"`, fall back to a comment:

```bash
tea comment 7 "**Requesting changes:** ..."
```

### Draft PR status may not be settable via the API

Some Forgejo versions silently ignore `draft: true` in the PR creation or PATCH payload.
If draft creation is not confirmed in the response, treat the PR as open and note the
limitation in a comment rather than retrying in a loop.

### `tea pulls review-comments` vs `tea pulls --comments`

- `tea pulls review-comments 7` — lists formal inline review thread comments
- `tea pulls 7 --comments` — lists general issue-style comments on the PR

Read **both** to get the full picture before starting a review or resolving comments.

---

## Workflow 2: PR Drafting

### Commit early and often at every milestone

Every time you finish a logical unit of work (a passing test, a complete sub-feature, a
refactor that compiles), commit and push. This keeps the work visible and recoverable.

```bash
git add -p          # stage intentionally; avoid committing unrelated changes
git commit -m "fix(auth): correct token expiry check (refs #42)"
git push -u origin fix/issue-42-short-description
```

Use conventional commits (`fix:`, `feat:`, `refactor:`, `test:`, etc.) so the PR log is
readable.

### Open a draft PR early

Open a draft as soon as the branch has its first commit so reviewers can follow along:

```bash
tea pulls create \
  --title "fix: correct token expiry check" \
  --body "Closes #42\n\n## What\n...\n\n## Why\n...\n\n## Testing\n_in progress_" \
  --base main \
  --head fix/issue-42-short-description \
  --draft
```

### When finished: update the PR body and request review

After all work is done and tests pass, update the PR description with results and evidence
(screenshots, test output, benchmark numbers).

> **Note:** `tea pulls edit` requires you to be inside the repo's working directory. If you
> are in a different directory, use `tea api PATCH` instead (see Known Limitations).

```bash
# From inside the repo clone:
tea pulls edit 7 \
  --title "fix: correct token expiry check" \
  --body "Closes #42

## What
...

## Why
...

## Testing
\`\`\`
$ go test ./... -run TestTokenExpiry
PASS  (12 tests, 0.3s)
\`\`\`

![screenshot of fixed behaviour](https://...)"
```

Mark ready for review (removes draft status) and notify reviewers:

```bash
# Remove draft by editing — tea doesn't have a dedicated undraft command;
# use the API endpoint instead:
tea api PATCH /repos/{owner}/{repo}/pulls/7 --input - <<'EOF'
{"draft": false}
EOF

tea comment 7 "Ready for review. Tagging @alice @bob."
```

**Yield.** Do not poll. Wait for the user to notify you that a review has arrived.

---

## Workflow 3: Handling Review Comments

### Read the review

When notified of a new review or comment:

```bash
# List review comments on the PR
tea pulls review-comments 7

# Or read the full PR with inline discussion
tea pulls 7 --comments
```

### Triage each comment

For each unresolved comment:
- **Agree** → make the change, commit, and resolve.
- **Disagree** → reply with a clear rationale; do not silently ignore.
- **Needs clarification** → reply asking what the reviewer meant.

Never resolve a comment without providing both a reason and evidence (code diff, test output,
or screenshot). This prevents re-raising the same issue.

### Resolve a comment

After fixing and pushing:

```bash
# Add a reply to the thread with your fix description and evidence
tea comment 7 "Fixed in abc1234 — moved validation to the service layer so it's reused by both the REST and gRPC paths. Test added in `auth_test.go:87`."

# Mark the review comment as resolved
tea pulls resolve <comment-id>
```

If a comment is a false positive (the code is intentionally written that way), explain why
and resolve with justification rather than a code change.

### Re-request review after all comments are addressed

```bash
tea comment 7 "All review comments addressed. Re-requesting review from @alice."
```

Yield again. When the next review cycle arrives the user will notify you.

### Taking previous review cycles into account

Before pushing back on a comment, check the full comment history to see whether the same
point was raised and resolved before. If it was, reference the earlier resolution:

```bash
tea pulls review-comments 7   # scroll through all, including resolved threads
```

Avoid re-introducing a previously-rejected approach without acknowledging that it was
discussed before.

---

## Workflow 4: PR Review (as reviewer)

### Read everything first

```bash
tea pulls 7 --comments
tea pulls review-comments 7
```

Read the full diff carefully before making any comments. Check the PR description for context
on what was intentional and what the author already tested.

### Manual e2e verification (when needed)

Check out the branch locally:

```bash
tea pulls checkout 7
```

Run the application, trigger the changed behaviour, and verify it works end-to-end. Use
screenshots or terminal output as evidence when leaving comments.

### Leave a structured review

Group findings by severity:
- **Blocking** — must be fixed before merge (correctness, security, API contract breaks)
- **Non-blocking** — suggestions the author may accept or decline
- **Nit** — style/naming, author's call

```bash
# Approve
tea pulls approve 7 --comment "LGTM. Nice cleanup of the validation logic."

# Request changes
tea pulls reject 7 --comment "Blocking: the token is not invalidated on logout (see comment on line 87)."
```

### Avoid duplicating resolved comments

Before posting a comment, scan resolved threads for the same point. If the author already
addressed it in a prior cycle, acknowledge the fix rather than raising it again.

---

## Common tea operations (reference)

### Issues

```bash
tea issues                         # list open issues in current repo
tea issues 42 --comments           # detail + comments
tea issues create --title "..." --body "..."
tea issues edit 42 --labels "bug" --assignees alice
tea issues close 42 / tea issues reopen 42
```

### Pull Requests

```bash
tea pulls                          # list open PRs
tea pulls create --title "..." --body "..." --base main --head branch
tea pulls approve 7 / tea pulls reject 7
tea pulls merge 7 --style squash
tea pulls checkout 7               # check out locally
tea pulls clean 7                  # delete merged branches
```

### Repositories

```bash
tea repos list
tea repos create --name my-repo --private
tea repos fork owner/repo
tea repos delete owner/repo        # confirm with user before running
```

### Releases, branches, labels, milestones

```bash
tea releases / tea releases create --tag v1.0.0 --title "v1.0.0" --note "..."
tea branches
tea labels / tea labels create --name "good first issue" --color "#7057ff"
tea milestones / tea milestones create --title "v2.0" --deadline 2025-12-31
```

### Comments & notifications

```bash
tea comment 42 "your message here"
tea notifications
tea open issues 42                 # open in browser
```

### Multi-repo / multi-login

```bash
tea issues list --repo myorg/myrepo --login myforge
tea api GET /repos/myorg/myrepo/topics    # raw API for endpoints tea doesn't wrap
```

### Output formats

```bash
tea issues list -o json | jq '.[] | {index,title}'
# Also: table (default), yaml, csv, tsv
```

## Login setup

```bash
tea logins list
tea login add --name myforge --url https://git.example.com
tea whoami
```

Config lives in `$XDG_CONFIG_HOME/tea` (`~/.config/tea` by default).

## Troubleshooting

- Run from inside a repo clone for zero-config `--repo` detection.
- Auth failures → `tea logins list` then `tea login add` to re-authenticate.
- Forgejo-specific endpoints → fall back to `tea api` with the raw path.
- Add `--debug` / `--vvv` to see HTTP traffic when something is unexpected.
