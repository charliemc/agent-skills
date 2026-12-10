# pr open

Pushes the current branch and opens its pull request, ready for review.

## Steps

1. **Check the branch.** The current branch is not the default branch and the working tree is clean. After `git fetch origin`, every commit in `origin/<default>..HEAD` follows the repository's commit convention (default: Conventional Commits). Check every commit, not only the last one: a commit made with `--no-verify` skipped the hook.
   - When the repository declares a commit linter (a `commitlint` config, or a `commit-msg` hook or CI job that runs one), run it the way the repository does, e.g. `npx --no -- commitlint --from origin/<default> --to HEAD`. A declared linter that cannot run fails the check.
   - Otherwise, review each commit message by eye.

   If any check fails, report it and stop.
2. **Push** with `git push -u origin <branch>`.
3. **Write the title**: the subject the squash commit will carry, in the repository's commit convention (default: Conventional Commits), without the pull request number. When step 1 ran a linter, pass the title through it the same way (e.g. `printf '%s\n' "$title" | npx --no -- commitlint`) and rewrite it until it passes.
4. **Write the body.** Fill the repository's pull request template when it has one. Otherwise use the default sections:
   - `## Summary`: two or three sentences on what changes and why.
   - `## Spec`: a link to the phase spec. Only when one exists.
   - `## Changes`: one bullet per notable change.
   - `## Validation`: the tests and checks that were run, and their result.
5. **Open it** with `gh pr create --title ... --body-file - --reviewer <owner>`, as a ready pull request (not a draft). The reviewer is the repository owner unless the user names someone else.
6. **Start [watch](watch.md)** on the new pull request.
7. **Report** the pull request URL to the user.

**Done when:** the pull request is open with review requested, `watch` is listening, and the user has the URL.
