# Project rules for Claude

## What this is

DockerBinLog is a holder repository for a single MSBuild binary log, created to support the issue
`dotnet/docs#38789`. There is no code and no build step. `Readme.md` is one line pointing at that
issue.

- `Publish.binlog`: the captured binary log, the reason the repository exists.
- `Readme.md`, `License.txt`: the pointer and the license.

## Editing it

There is almost nothing to change here. Do not delete `Publish.binlog`, it is the whole point of the
repository.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Comments in any file are **English**, regardless of the language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages nor documentation. Use a regular
  hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`.
