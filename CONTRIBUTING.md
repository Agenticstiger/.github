# Contributing to Agenticstiger repositories

These defaults apply to every repository in this organization that has no
CONTRIBUTING file of its own. Where a repository's own CONTRIBUTING.md or
AGENTS.md says something different, the repository's file wins.

## CI minutes

GitHub Actions is free on standard runners in public repositories. In private
and internal repositories every runner-minute past the plan's included minutes
is paid, and once the organization's Actions budget runs out, private CI stops
until the next month. So, in every repository:

- Give every job a `timeout-minutes`. Without one, a hung job runs for six hours.
- Run heavy work weekly or on demand, not on every merge and not nightly. A new
  schedule, or a new workflow that runs on every push to the default branch,
  states its monthly cost in runner-minutes in its pull request.
- Use the standard `ubuntu-*` runners. Larger runners are billed even in public
  repositories, and macOS and Windows runners cost several times more per minute
  in private ones.
- Cancel superseded runs (`concurrency` with `cancel-in-progress` on pull
  requests), and skip jobs that a change cannot affect.
- Push finished batches, not every fixup: each push to a pull request runs its
  checks again.
- Before a public repository goes private, or gets a private copy or mirror,
  trim or turn off its Actions. Schedules and Dependabot in a private copy of a
  busy public repository can cost more than any private repository.

## Paid features

Leave features that bill per use, such as AI findings in Code Quality, switched
off unless the organization has budgeted for them.

## Merging

Where a repository has a merge queue, merge with `gh pr merge <number> --auto`,
never with `--admin`. A squash merge turns the pull request's title and
description into the commit on the default branch, so write both for
`git log`: a conventional-commit title and no tool footers.
