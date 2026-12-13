# AGENTS.md: operator-kit

`@imogenlabs/operator-kit`, an OpenClaw plugin that scaffolds an AI operator workspace
(identity, memory, instincts, cron jobs, agent roles) from the files in `templates/`.
Entry point `index.ts`, manifest `openclaw.plugin.json`. Public repo: nothing private goes
in any file here.

## Commands

`package.json` has no build, test or lint script, and there are no workflows. A change is
checked by reading it against the README's scaffold tree and, where the OpenClaw tooling is
installed, by installing the plugin and looking at the files it writes. To check a change
in this checkout, install it by path (`openclaw plugins install --link .`); installing
`@imogenlabs/operator-kit` by name tests only the published package. Use an empty
workspace: the scaffold skips files that already exist, so an old file can hide a changed
template. Where the tooling is not installed, say "could not check", not "works".

## Rules

- `templates/` is what customers receive. Write it in plain words, with no machine
  addresses, logins, tokens or names of people. `templates/AGENTS.md` is a template for
  the customer's workspace, not the rules for this repo.
- Keep the README's scaffold tree and component table in step with `templates/` and
  `index.ts`.
- Dependencies are pinned to exact versions. Do not add one without a reason.
- Never put a login, token or private address in a template, a sample or the README.

## Branches and pull requests

- One change per branch and pull request, against `main`, as the merged pull requests
  here show: `type/KEY-short-slug`, title `type: KEY imperative subject`.
- No `Co-Authored-By` lines. Never push to `main` without the owner's yes. Publishing to
  npm only with the owner's yes.

## Forbidden outright

- Any recursive force delete, in any spelling.
- `git stash`, or any git command that throws away uncommitted work.

## Read when

| When you are about to...        | Read                     |
|---------------------------------|--------------------------|
| Change what gets scaffolded     | README.md, index.ts      |
| Change the plugin's settings    | openclaw.plugin.json     |
| Change a customer's template    | templates/               |
