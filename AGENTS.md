# AGENTS.md — Peekora project rules

The single source of rules for everyone who changes this repository: people and AI agents (Claude Code, Codex and others). `CLAUDE.md` imports this file and does not duplicate it. A rule changes only here, and only through an Issue and a PR (see below).

## Mandatory GitHub workflow

**1 Issue → 1 Branch → N Commits → 1 Pull Request.**

This applies to **every** change in the repository: source code, documentation, review results, specifications, design docs and memos, skills, configuration, tests, CI and infrastructure. No exceptions: a README typo also goes through an Issue and a PR.

### 1. Issue first

Before starting any task:

1. Check whether a suitable open Issue already exists: `gh issue list --state open`. If it does, work in it and do not create a new one.
2. Otherwise, create an Issue with:
   - **Description:** what changes and why.
   - **Acceptance criteria:** a `- [ ]` checklist that makes "done" unambiguous.
   - **Labels:** exactly one type label, plus area labels where relevant (see "Labels").
3. No change without an Issue. If a separate task comes up along the way, it gets its own Issue.

### 2. One branch per Issue

- Branch from an up-to-date `main`: `git fetch origin && git switch -c <type>/<issue>-<slug> origin/main`.
- Name format: `<type>/<issue>-<slug>`, e.g. `feat/12-telegram-ingestion`, `docs/14-competitor-analysis`.
- Types: `feat`, `fix`, `docs`, `chore`, `process`, `research`, `ci`, `test`, `refactor`.
- One branch holds work for one Issue only.

### 3. Commits reference the Issue

- **Every** commit message contains the Issue number.
- Format: `<type>: <what changed> (#<issue>)`, e.g. `feat: read order chats via MTProto (#12)`.
- A branch may have any number of commits (N), all for its own Issue.
- Never rewrite published `main` history: no force push, no rebasing published commits.

### 4. One Pull Request per Issue

- When the task is done, open a PR from the Issue branch into `main`.
- The PR description contains:
  - `Closes #<issue>` when all acceptance criteria are met;
  - `Refs #<issue>` when the task is only partly done (the Issue stays open and the PR lists what is left).
- Fill in the description using `.github/pull_request_template.md`: what changed and how it was verified.
- The repository owner merges PRs. An agent does not merge a PR unless explicitly asked to.

### 5. No direct pushes to `main`

- `main` is protected by a ruleset: changes only via PR, force pushes and branch deletion are blocked, and the `issue-link` CI check is required.
- An agent never runs `git push` to `main`, even if it is technically possible.

### 6. Work done without an Issue

If a change has already landed without an Issue:

- create an Issue labelled `retroactive`, state plainly that it was created after the fact, and list the related commits;
- do not rewrite commit history or fake the timeline;
- close the Issue with a comment linking the commits.

## Language

Everything in the repository and on GitHub is written in **English**: documentation, memos and design docs, `AGENTS.md`, `CLAUDE.md`, `README.md`, templates, CI messages, Issues, PRs, commit messages and label descriptions.

## No AI attribution

Commits, PRs, Issues and documents carry no AI-tool attribution: no `Co-Authored-By` trailers for AI assistants and no "Generated with …" footers. The human who opens the change is its author.

## Labels

| Label | When |
|---|---|
| `enhancement` | new product functionality |
| `bug` | bug fix |
| `documentation` | documentation, memos, specifications |
| `research` | interviews, audits, market and competitor analysis |
| `process` | development rules and process, templates |
| `infra` | CI/CD, deployment, GitHub settings |
| `chore` | repository maintenance that does not change product behaviour |
| `retroactive` | Issue created after the fact for work already done |
| `gstack`, `office-hours`, `idea-validation`, `discovery` | area labels for work with gstack skills |

## Automated checks

Every PR runs `.github/workflows/issue-link.yml` (the `issue-link` check). It fails when:

- the PR description has no `Closes #N` or `Refs #N`;
- any commit in the PR lacks `#N` (merge commits excepted);
- the branch name does not match `<type>/<issue>-<slug>`.

## Other rules

- **Privacy.** Names of interviewees, users and customers never enter the repository; use roles or initials. File names never contain people's names.
- **Secrets.** `.env*` and `.claude/settings.local.json` are never committed.
- **gstack skills.** Artifacts that skills write into the repository (`docs/designs/`, `docs/memos/`, review reports) follow the same workflow. This includes PRs created by `/gstack-ship`: they also need `Closes #N` or `Refs #N`.
