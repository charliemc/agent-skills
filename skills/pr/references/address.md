# pr address

Applies and answers the review comments on the pull request of the current branch.

## Steps

1. **Collect** every comment not yet answered from a trusted author (see Trusted feedback in [SKILL.md](../SKILL.md)), skipping the agent identity's own:
   - unresolved review threads (GraphQL `pullRequest.reviewThreads`, with each thread `id` and its comments);
   - the body of each submitted review;
   - pull request conversation comments posted after the agent's last reply.
2. **Classify** each comment:
   - **Direct fix**: bounded, and the code change is clear and immediate (rename, move a file, reorder, remove a comment, drop a test).
   - **Decision**: it needs a choice between options, a longer debate, or an open-ended solution.
   - **Deferred**: the reviewer leaves it for later work, so it changes nothing in this pull request.
   - **Question**: it asks for an explanation and needs no change.
3. **Apply** every direct fix. Commit by logical change, each commit subject in the repository's commit convention (default: Conventional Commits). Decision comments change no code.
4. **Validate** locally by running the same checks CI runs: read them from the CI workflow files, or, without CI, run the project's test and lint scripts. Fix any failure before going on.
5. **Push.**
6. **Reply** in every thread, as the agent identity, with no prefix:
   - a direct fix names what changed and cites the short SHA of the commit;
   - a decision lays out the options with a recommendation and asks the user to choose;
   - a deferred comment is acknowledged as noted for later work;
   - a question gets the answer.

   Reply to a review thread with `POST repos/{owner}/{repo}/pulls/{number}/comments/{comment_id}/replies`, and to a review body or conversation comment with a new conversation comment that quotes it.
7. **Resolve** the direct-fix and deferred threads, with the GraphQL `resolveReviewThread` mutation: they need nothing more from the user, and an open thread blocks the merge on a branch that requires resolved conversations. Decision and question threads stay open for the user.
8. **Wait for CI** on the new head using the listener in [watch](watch.md), then read `gh pr checks`. When a failure comes from this round's changes, fix it and return to step 4. When it comes from elsewhere (flaky, infrastructure, unrelated), report it and stop.
9. **Report** to the user: the threads resolved, the comments deferred to later work, the threads left open and why, any untrusted comments skipped, and the CI result.

**Done when:** every collected comment has a reply, direct-fix and deferred threads are resolved, the push is on the remote, and CI is green or its outside failure is reported.
