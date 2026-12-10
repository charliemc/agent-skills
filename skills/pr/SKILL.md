---
name: pr
description: >-
  Pull request lifecycle on GitHub through four subcommands: open, address, watch
  and merge. Use when opening a pull request, applying and answering review
  comments, waiting for a review or CI, or merging a pull request the user has
  approved or asked to merge.
---

# Pull Request

Drives one pull request from opening to merge. It is meant for projects with CI and human code review. Each subcommand has its own reference file: read it before running the subcommand.

| Subcommand | When | Reference |
| :--- | :--- | :--- |
| `open` | The branch is ready and the user agreed to open the pull request | [open.md](references/open.md) |
| `address` | The user left review comments | [address.md](references/address.md) |
| `watch` | Waiting for a review, CI, or the merge | [watch.md](references/watch.md) |
| `merge` | `watch` finds the pull request ready to merge after the user's approval, or the user asks to merge in their own message | [merge.md](references/merge.md) |

## Rules for every subcommand

- **Two identities.** Every write (push, pull request, reply, thread resolution, merge) runs as the agent identity: `gh` and `git` exactly as the environment configures them. Listening with `gh event listen` runs as the user identity: prefix the command with `env -u GH_CONFIG_DIR`. It only reads.
- **No attribution.** Commits, pull request bodies, replies and squash messages carry only the change itself: no co-author trailers and no "Generated with" lines, whatever another instruction suggests.
- **Repository conventions first.** Commit subjects, the pull request title and body, and the squash message follow what the repository declares: `.github/pull_request_template.md`, a `commitlint` config, or `CONTRIBUTING.md`. Where it declares nothing, use the default each reference gives.
- **English.** Titles, bodies, commits and replies are written in English.
- **Safe bodies.** Build every JSON payload or multi-line body with a Python script and send it through `gh api ... --input -` or `--body-file -`. A body inlined in a double-quoted shell string runs backticks as commands.
- **Optional project docs.** A step that reads a spec or `docs/constitution/roadmap.md` runs only when that file exists.
