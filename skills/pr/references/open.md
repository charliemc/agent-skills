# pr open

Pushes the current branch and opens its pull request, ready for review.

## Steps

1. **Check the branch.** The current branch is not the default branch, the working tree is clean, and every commit since the default branch has a Conventional Commits subject. If any check fails, report it and stop.
2. **Push** with `git push -u origin <branch>`.
3. **Write the title**: the Conventional Commits subject the squash commit will carry, without the pull request number.
4. **Write the body** with these sections:
   - `## Summary`: two or three sentences on what changes and why.
   - `## Spec`: a link to the phase spec. Only when one exists.
   - `## Changes`: one bullet per notable change.
   - `## Validation`: the tests and checks that were run, and their result.
5. **Open it** with `gh pr create --title ... --body-file - --reviewer <owner>`, as a ready pull request (not a draft). The reviewer is the repository owner unless the user names someone else.
6. **Start [watch](watch.md)** on the new pull request.
7. **Report** the pull request URL to the user.

**Done when:** the pull request is open with review requested, `watch` is listening, and the user has the URL.
