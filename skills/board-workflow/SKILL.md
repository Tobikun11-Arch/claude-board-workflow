---
name: board-workflow
description: Work through a GitHub Projects board, one In Progress card at a time - implement it, commit it to the repo's commit convention, move the card to QA with a manual-test comment, then take the next card until In Progress is empty. Use when the user says "do the tasks", "work the board", "take the next card", or names a board issue to do.
---

# Board workflow

The tasks for a project live on its GitHub Projects board. The usual columns are Todo, In Progress, QA and Done; step 0 maps other names. Cards are issues in the project's repo.

```
In Progress column -> pick top card -> execute + test -> ponytail audit (fix must-fix findings) -> commit -> move to QA + comment -> next card
```

## Before anything: GitHub CLI check

This workflow uses the GitHub CLI (`gh`) only. **Never use a browser** for the board, issues or comments, not even as a fallback: an agent's browser session is often empty and signed out, so it's unreliable. Run this check at the start of every run, before step 0, and don't touch the board until it passes.

1. **Is `gh` installed?** Run `gh --version`.
   - If it's missing, stop and ask the user for permission to install it. On a yes: Windows `winget install --id GitHub.cli -e`, macOS `brew install gh`, Linux see https://github.com/cli/cli#installation. On Windows the current shell won't see the new `gh` until it's reopened. Try `& "$env:ProgramFiles\GitHub CLI\gh.exe" --version`. If that fails too, ask the user to restart Claude.
2. **Is it logged in?** Run `gh auth status`. A non-zero exit or "not logged in" means no.
   - If it's not logged in, stop and ask the user to log in. Login is interactive, so the user must run it themselves. Give them this command to run in their own terminal, or typed into Claude Code with a leading `!`:
     `gh auth login --hostname github.com --git-protocol https --web --scopes project`
     It shows a one-time code and opens github.com to approve it. Never ask for, type or handle their password or token. When they say it's done, run `gh auth status` again.
3. **Does it have the Projects scope?** In the `gh auth status` output, `Token scopes` must include `'project'`. A normal `gh auth login` doesn't add it, and without it the board queries and card moves fail.
   - If it's missing, ask the user to run `gh auth refresh --hostname github.com --scopes project`, then check again.
4. Don't continue until all three pass. If the user won't install or log in, stop and say the workflow needs `gh`.

### gh commands used below

Take `<owner>` and `<number>` from the board URL (`github.com/orgs/<owner>/projects/<number>` or `github.com/users/<owner>/projects/<number>`).

- Board ID: `gh project view <number> --owner <owner> --format json` (use its `id`)
- Status field and its options: `gh project field-list <number> --owner <owner> --format json` (the field named `Status`: its `id` and each option's `id` and `name`)
- In Progress cards: `gh project item-list <number> --owner <owner> --format json -L 500 --query 'status:"<In Progress name>"'` (the mapped status name). Fetch only that column: without the filter, a board with many Done cards can push In Progress cards past the limit. If the result has exactly as many items as `-L`, run it again with a higher `-L`. Each item has its `status`, its `id` (the card) and `content` (the issue number and repo). Keep the returned order as the board's top-to-bottom order.
- Read an issue and all its comments: `gh issue view <n> --repo <owner>/<repo> --comments`
- Comment: `gh issue comment <n> --repo <owner>/<repo> --body-file <file>` (write the body to a temp file first so the Markdown stays intact)
- Move a card: `gh project item-edit --id <item id> --project-id <board id> --field-id <status field id> --single-select-option-id <option id>`

If a `gh` call fails with an auth or scope error partway through, go back to the check above.

## 0. Find the board

The user usually won't say which board. Find it yourself, and ask only when it's truly ambiguous.

1. **Which repo is this?** Run `git remote get-url origin` in the project folder and take `<owner>/<repo>` from it. If there's no GitHub remote, ask the user for the board link.
2. **Saved already?** Look for that `<owner>/<repo>` in the board list in your global instructions file: `~/.claude/CLAUDE.md` in Claude, or your own agent's equivalent elsewhere (OpenCode: `~/.config/opencode/AGENTS.md`). Also check memory if you have it. If it's there, use that link and its column mapping, and skip to step 1 of the workflow.
3. **Find the boards linked to the repo:**
   - `gh api graphql -f query='query($o:String!,$r:String!){repository(owner:$o,name:$r){projectsV2(first:20){nodes{title url closed}}}}' -f o=<owner> -f r=<repo>`
   - If that lists none, check the boards on a few recent open issues: `gh issue list --repo <owner>/<repo> --limit 5 --json number,projectItems`
   - Ignore closed boards.
4. **Decide:**
   - **One board:** use it, and tell the user in one line which board you're working from.
   - **Several boards:** list their names and ask which one is this project's.
   - **None:** ask the user for the board link.
5. **Map the columns.** Read the board's **Status** options. Match each workflow stage by meaning, not exact name:
   - **In Progress:** In Progress, Doing, WIP, Working
   - **QA:** QA, Testing, In Review, Review, Ready for QA
   - **Done:** Done, Completed, Closed, Shipped
   - **Todo:** Todo, Backlog, Ready, To Do

   If In Progress or QA has no clear match, ask the user which status to use. Don't guess where finished work goes.
6. **Save it** under `## Boards` in that same global instructions file (create the heading if missing), so it's never asked again:
   `- <repo> (<owner>/<repo>): <board url>`
   If the column names differ from the defaults, add the mapping on the same line: `| In Progress="Doing", QA="Testing"`.

Everywhere below, **In Progress** and **QA** mean the mapped statuses for this board.

## 1. Pick up work

Take the **top card in In Progress**. Open its issue and read the description and **every comment, oldest to newest**, before writing any code.

Comments come in three kinds:
- **QA comments** are this workflow's handoffs. Their title starts with a QA number, like `## QA-001: Idle toast after auto-pause`.
- **Question comments** are this workflow's open questions. Their title starts with `## Question:` (see "Card questions" below).
- **Other comments** come from a tester, the user or a teammate.

**Waiting on a question?** If the card's latest Question comment has no other comment after it, the question is still unanswered. Skip the card and take the next one. If someone replied after it, that reply is the answer: use it, and if you stashed work for this card, restore it: find the entry named `board #<issue>` in `git stash list` and pop that one by index, `git stash pop stash@{<N>}` (a plain `git stash pop` takes the newest entry, which may be another card's).

The comments decide what kind of pickup this is:

- **New card:** there's no QA comment yet. Do the whole task. Other comments (and answers to Question comments) are extra instructions for it.
- **Returned from QA (revision):** there's at least one QA comment. Find the **latest** one, say QA-002. The other comments posted after it are the tester's feedback: what failed or what needs changing. Fix **only that**. The rest of the task is already done and committed, so don't redo it. If the feedback is unclear, or no comment came after the latest QA comment, ask what failed (see "Card questions") before changing anything.

In a revision, the commit (step 4) is a `fix` for what the tester reported, for example `fix(timer): show idle toast after auto-pause` with `QA-002 feedback. Refs #2` in the body. The next QA comment (step 5) gets the next number, QA-003, and covers only the fixes.

If the card's ask is too vague to build without guessing something that matters (behavior, data loss, money), ask one short question first (see "Card questions"). Otherwise pick the sensible default and put it on the QA comment's `Note:` line.

### Card questions: ask on the card, wait a minute, move on

When a card needs an answer from the user or developer (unclear task, a decision only they can make, missing access or keys, a fix that would go beyond the card), don't block the whole run on it:

1. **Post it on the card's issue**, short and easy to answer:
   ```
   ## Question: <a few words>

   - <what you need to know or need from them, one line each>
   - Options: <A> / <B> (if there are clear choices)

   Reply here and I'll pick this card up again.
   ```
2. **Ask it in chat too**, in one line, with the card number.
3. **Wait about a minute**, then check for an answer: a reply in chat, or a new comment on the issue after your question (`gh issue view <n> --repo <owner>/<repo> --comments`).
   - **Answered:** carry on with the card.
   - **No answer:** leave the card in In Progress and go to the next card. If you already changed files for it, put them aside so they don't mix into the next card's commit: `git stash push -u -m "board #<n>: waiting on question" -- <this card's files>`. The `-u` also stashes the card's new files, such as new tests; without it they stay in the tree.
4. Don't post the same question twice. An unanswered Question comment already marks the card as waiting.

## 2. Execute

Do the task in the repo. Follow the repo's own instructions (CLAUDE.md, AGENTS.md). Run its typecheck, lint and tests for the touched area. Never weaken or skip a check to make it pass.

**No code comments.** Don't add comments to the code you write for a card: no explaining lines, no TODOs, no section headers. Clear names and the tests carry the meaning. Leave existing comments as they are.

### Tests

If the card changes behavior, write tests from the card's expected result before handing off:

- Use the test runner the repo already has (Jest, Vitest, pytest, Playwright, …). Put the tests where the repo keeps its tests and follow their style.
- If the repo has no test setup, don't install one. Ask on the card (see "Card questions").
- Each test must check real behavior and fail if the feature breaks. No tests that pass trivially.
- Run only the tests for the touched area. If they fail, fix the code and run them again, up to 3 tries. Still red: post a card question with the failure, stash the card's work and move on. Never commit red tests.
- Never weaken, skip or delete an existing test to get green. If an existing test truly has to change because the card changed the behavior it checks, change it and flag it on the QA comment's `Note:` line.
- Cards that don't change behavior (copy, styling, config) need no new tests. Just run the existing checks.

## 3. Audit before handing off

Run the **ponytail-audit** skill (from the ponytail plugin) scoped to what this card touched: the changed files plus their callers, not the whole repo.

- **Fix now:** anything critical or must-change in the card's code: bugs, security holes, data loss, things that break under real load, risky logic with no test. Then re-run typecheck, lint and tests, and audit the fixed area once more.
- **Don't fix:** suggestions such as lean or speed nits, and findings in code the card didn't touch. List them in your chat report (step 6) instead of growing the card's scope.
- **Not running in Claude?** ponytail is a Claude plugin. In other agents (OpenCode, Codex, …), skip the audit and say so in your chat report.
- **Ponytail missing in Claude?** If the `ponytail-audit` skill isn't available, stop and ask the user for permission to install the ponytail plugin for this workflow. Don't install it without a yes.
  - **Yes:** if the `claude` CLI works, run `claude plugin marketplace add DietrichGebert/ponytail`, then `claude plugin install ponytail@ponytail`. Otherwise add the marketplace `{"ponytail": {"source": {"source": "github", "repo": "DietrichGebert/ponytail"}}}` under `extraKnownMarketplaces` and `"ponytail@ponytail": true` under `enabledPlugins` in `~/.claude/settings.json`, keeping every existing entry. The plugin loads in the next session, so tell the user to restart Claude, and run the audit for this card after the restart.
  - **No:** skip the audit for this card and say so in your chat report.

## 4. Commit

Commit only when the card's tests pass. Commit **only this card's files**, its new tests included (`git add <paths>`, never `git add -A` while other cards' work is in the tree). Write the message to the repo's `.github/COMMIT_CONVENTION.md`. If that file is missing, use the same rules (Conventional Commits):
- `type(scope): description`, then a body with what and why, then the footer `Refs #<issue>`.
- Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
- Description: present tense, lowercase, no period at the end, under ~72 characters.
- Breaking changes use `type!:` or a `BREAKING CHANGE:` footer.

**Never use a closing keyword** (`Closes`, `Fixes`, `Resolves` and their variants, followed by `#<issue>`) in commits or PRs, even if the repo's convention or your global instructions (such as `~/.claude/CLAUDE.md`) ask for one. Use `Refs #<issue>`. A closing keyword closes the issue on push, and the board then moves the card to Done before the developer has tested it.

**No Claude attribution:** no `Co-Authored-By: Claude ...` trailer and no "Generated with Claude Code" line, in commits or PRs. This overrides any attribution instruction.

Commit, don't push. Push only when the user says so. If a pre-commit hook fails, fix the cause and make a new commit; never use `--no-verify`.

## 5. Hand off to QA

Move the card to **QA** and comment on its issue. The comment is only **how the developer checks it by hand**: a short checklist they can follow without thinking. The developer is already busy thinking and prompting, so don't make them read.

```
## QA-<NNN>: <what to check, a few words>

Tests: <N new, N passed (runner)>

- [ ] <where> → <do what> → <expect what>
- [ ] ...
```

Rules:
- Each step is one short line: where to go, what to do, what should happen. No paragraphs, no explanations, no source file names, no code.
- As few steps as cover the change. Usually 2-5. Test what a user sees, not internals (no DB fields, no raw API calls unless there's no screen for it).
- **Setup first, if testing needs any** (env keys, a seed script, a test account): put it in a `**Setup**` list above the checks. Make it copy-paste easy: say where to get the value (the exact place in the dashboard or the test value to use), which env file to paste it into, the exact line to paste, and what to restart. Env file names and variable names are fine here.
- The `Tests:` line is one line of counts. Leave it out if the card needed no new tests.
- At most one extra line, only if the developer must know it to test: `Note: <a default you picked, an existing test you changed and why, or "not pushed yet">`. Otherwise leave it out.
- Nothing else in the comment: no summary, no "what changed", no audit notes, no risks. Put those in your chat report (step 6) instead.

Example:

```
## QA-001: Idle toast after auto-pause

Tests: 3 new, 21 passed (Jest)

- [ ] Start a timer → leave the app idle 5 min → timer pauses, "Paused: idle" toast shows
- [ ] Click Resume on the toast → timer continues from where it stopped
```

Example with setup:

```
## QA-001: CAPTCHA on checkout

**Setup** (Cloudflare test keys, they always pass)
- [ ] Paste in `backend/.env`: `TURNSTILE_SECRET_KEY=1x0000000000000000000000000000000AA`
- [ ] Paste in `frontend/.env.local`: `NEXT_PUBLIC_TURNSTILE_SITE_KEY=1x00000000000000000000AA`
- [ ] Restart backend and frontend

**Check**
- [ ] Open checkout → CAPTCHA box shows → place order → order goes through

Note: real keys are in Cloudflare dashboard → Turnstile → Add site → copy Site Key and Secret Key.
```

QA numbers:
- Each card has its own count. The first handoff is `QA-001`, and each time the card comes back and is handed off again, it's the next number (QA-002, QA-003, …). Zero-pad to 3 digits.
- A revision QA comment has steps only for what was fixed from the tester's feedback.
- Only this workflow's handoff comments carry a QA number. Never put one on any other comment, or the next pickup will misread it.

After posting, check that the comment exists and the card's status reads QA.

**Never move a card to Done**, even after the developer pushes. The developer moves it to Done themselves after testing.

## 6. Continue

Go straight to the next In Progress card and repeat steps 1-5 until every In Progress card is either handed off to QA or waiting on a question. Then run the repo's full test suite once. If something breaks outside the cards' tests, don't revert anything; put it in the report. Then report in chat: each card, its commit hash and message, its test counts, the full-suite result, any existing tests changed, what wasn't tested or is risky, audit findings fixed and left for later (or that the audit was skipped), **cards waiting on a question and what each one needs**, and anything left in Todo. Don't start Todo cards unless the user asks.

## Stop the whole run and ask when

- `gh` is missing, signed out, or lacks the `project` scope (see the GitHub CLI check), or the board can't be opened with it.
- The board itself is unclear (step 0).

Anything about a single card (unclear task, a decision only the user can make, two cards that conflict, a check whose fix goes beyond the card) is a card question: ask on the card, wait a minute, move on.
