# wrapped

A Quarto filter extension that wraps body text around figures in HTML, PDF
through LaTeX, PDF through Typst, and Word. The design is in
`cairn/DESIGN.md`, and the research for each format is in
`cairn/references/wrap-mechanisms.md`.

## Conventions

- The version in `_extensions/wrapped/_extension.yml` rises at release, not
  at each merge. A change to `wrapped.css` or another shipped file keeps the
  version as it is until the next release.
- Users install from `main` (`quarto add jmgirard/wrapped`), so `main` must
  render without errors at every commit.
- Run the tests with `python3 tests/verify.py` from the repository root.
- The documentation site is in `docs/`. Render it with `quarto render docs`.
  The Distribution paragraph of `cairn/DESIGN.md` says how CI publishes it.
  A rule for users goes on a site page, not in the README.

## Project tracking (cairn)

This repo uses the cairn plugin. Work goes through its `/cairn` skill:

- **Any request**: `/cairn start`. It handles a trivial edit itself (no
  runtime surface: a typo, a comment, a ROADMAP row), and it plans anything
  else on a branch and takes it to review.
- **Work in flight**: `/cairn resume` picks it up, and `/cairn review` ships it.
- **Status or "what's next"**: `/cairn status`.

Never build on the default branch. Nothing reaches it without the user's
approval at the merge question, or for a trivial edit their request.

Candidates are in `cairn/ROADMAP.md`, and the toolchain commands are in
`cairn/PROFILE.md`. Plans live outside the repo, in the home folder that
`/cairn status` prints. Never record status or TODOs in this file.
