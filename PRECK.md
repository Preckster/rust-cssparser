# This repository is a fork of cssparser

This is **not the cssparser project**, and it is **not affiliated with it**. It is
a fork of [`servo/rust-cssparser`](https://github.com/servo/rust-cssparser), kept
so that the browser in
[`preck-dev/project-sisu`](https://github.com/preck-dev/project-sisu) can use a
correction that no release of cssparser has yet. If you want cssparser, use
cssparser: <https://github.com/servo/rust-cssparser>.

## Licences

cssparser's licence applies here unchanged: the Mozilla Public License 2.0
(`LICENSE`, exactly as in cssparser). Its authors keep the credit for their work:
the history of cssparser up to its release 0.38.0 is in this repository as it was,
and a commit that we take from its `main` keeps its author. Our own changes are
offered under the same licence.

## Branches

- `preck-0.38` is the default branch. It starts at the commit
  `d128a90e1203fc4afb959420d6dc5e24f77a3191`, from which cssparser 0.38.0 was
  published (its package on crates.io names that commit), with our commits on top.
- The branch only moves forward: no forced pushes and no deletion, so that every
  commit that the browser has pinned stays reachable.
- **This fork is meant to go away.** When a release of cssparser has every topic
  below that was taken from upstream, the browser goes back to the release, and
  nothing more is done here. If a release has only some of them, it gets a new
  branch, named after it, with the topics that are still needed applied again.

## Rules for changes

- A change reaches `preck-*` only through a pull request in this repository,
  reviewed before it is merged with a merge commit.
- **One topic per change.** A topic has a short name, and every commit of it
  starts its subject with that name in square brackets. Every commit is signed
  off (`git commit -s`).
- Edits to cssparser's own files are kept small: no reformatting, no renaming, no
  moving, no refactoring.
- A commit that starts or ends a topic changes that topic's row below.
- Nothing is opened, commented on or reacted to in any repository of the Servo
  project from here, and nothing is offered to it, unless the owner of this
  repository has decided so.
- `git log --oneline d128a90e..preck-0.38` lists our changes.

## Topics

| Topic | What it does | Why we need it | Issue in the browser | When it can go |
| --- | --- | --- | --- | --- |
| `github` | Removes cssparser's `.github` directory, with its workflow. | Workflows that arrive with another project's files would run here. | None. | Stays. |
| `preck` | Adds this file, and a notice at the top of `README.md` that points to it. | So that nobody mistakes this repository for cssparser. | None. | Stays. |
| `bad-url-escape` | Servo's commit `2436e4330d8fa0c5208c12c6d2306f5e2a43c71f` of 16 November 2026, applied with `git cherry-pick -x`, its test included. In an unquoted `url(` that is not valid because something follows a space, an escaped `)` right after that space no longer ends the token. One place in `src/tokenizer.rs` was settled by hand, because `main` had by then merged the tokenizer into the parser: the argument is called `tokenizer` here and `parser` there. | A style sheet has to be read as the standard says and as other browsers read it. | preck-dev/project-sisu#948 | With the first release after 0.38.0 that has the commit. |
| `stray-brace` | Servo's commit `3a1d1c7a2980ab59d4e5fed7fe666dcbe265d132` of 7 October 2026, applied with `git cherry-pick -x`, without a conflict. A `}` that closes nothing, in a list of declarations that is not inside a block (a `style` attribute, `cssText`), is no longer skipped: it makes what follows it invalid, up to the next semicolon. The original has no test in this repository; `stray_closing_curly_bracket_in_declarations` in `src/tests.rs` is ours. | `style="}color:red"` applied here and in no other browser. | preck-dev/project-sisu#2505 | With the first release after 0.38.0 that has the commit. |
