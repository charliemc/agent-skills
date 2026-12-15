# pr merge

Squash-merges the pull request and cleans up. It runs in two cases only:

- `watch` finds the pull request **ready to merge**: the user approved it. Their approval is their request to merge.
- The user asks to merge in their own message.

Green CI alone, or an approval from the agent identity, is never a request to merge.

## Steps

1. **Check the gates** with `gh pr view --json reviewDecision,statusCheckRollup`:
   - `reviewDecision` is `APPROVED`;
   - at least one check exists, and every check passed or was skipped.

   If a gate fails, including a pull request with no checks at all, report it and stop.
2. **Build the squash message.** Follow the squash format in `CONTRIBUTING.md` when it defines one. Otherwise, by default:
   - subject: the pull request title followed by ` (#<number>)`;
   - body: one `- <subject>` line per branch commit, in order, read from the REST API: `gh api repos/{owner}/{repo}/pulls/<number>/commits --paginate --jq '.[].commit.message | split("\n")[0]'`. Do not use `gh pr view --json commits`: its `messageHeadline` cuts long subjects with `…`.
3. **Merge** with `gh pr merge <number> --squash --subject ... --body-file - --delete-branch`. This deletes the remote and local branch.
4. **Update the default branch**: switch to it, `git pull --ff-only`, and `git fetch --prune`. Delete the local branch if it is still there.
5. **Check the roadmap**: when `docs/constitution/roadmap.md` exists, confirm it marks the merged phase as done. Report a mismatch to the user; leave the file untouched.
6. **Report** the merge commit and the roadmap check, then stop.

**Done when:** the pull request is merged, both branches are gone, the local default branch matches the remote, and the roadmap check is reported.
