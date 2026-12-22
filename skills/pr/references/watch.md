# pr watch

Listens to the pull request's events in the background and reacts to each one, until the pull request is merged or closed or the user stops it. Listening costs no API quota while idle.

## Listener

Run it as a background command under the listener identity (see Two identities in [SKILL.md](../SKILL.md)), so the agent is re-invoked when it exits. With the user's own account as the listener:

```bash
env -u GH_CONFIG_DIR gh event listen \
  --resource <pull request URL> \
  --event com.github.pull_request.review.submitted.v1 \
  --event com.github.pull_request.state.changed.v1 \
  --event com.github.pull_request.merge_conflict.v1 \
  --event com.github.pull_request.check_suite.status.changed.v1 \
  --timeout 6h
```

- It exits after the first event, printing it as one JSON line. Exit status 8 means the timeout passed with no event.
- Earlier events are not replayed, and an event can arrive twice. Once the listener reports it is attached, read the pull request's current state, and after each event read the state again instead of trusting the event alone.
- When no available account can listen, read the pull request's state every 5 minutes instead, and react the same way.

## Steps

1. Start the listener.
2. When it exits, read the current state and react:
   - **Review submitted by an untrusted author** (see Trusted feedback in [SKILL.md](../SKILL.md)): report it to the user, and nothing else.
   - **Review submitted by a trusted reviewer other than the agent identity**:
     - `CHANGES_REQUESTED` or `COMMENTED`: run [address](address.md).
     - `APPROVED` with no comments: run [merge](merge.md) when the pull request is ready to merge. If CI is still running, wait for its event.
     - `APPROVED` with comments: read them. A comment that asks for a change in this pull request (when unsure, treat it as one): run [address](address.md) and wait for a new approval. A note for later work: reply that it is noted, resolve its thread, and run [merge](merge.md) when the pull request is ready to merge. Report the note to the user with the merge.
   - **Check suite succeeded**: run [merge](merge.md) when the pull request is ready to merge.
   - **Check suite failed**: read the failing log (`gh run view --log-failed`), and report the cause to the user. The fix waits for the user, unless `address` is waiting on this CI run. Do not merge.
   - **Merge conflict**: report it to the user.
   - **Merged or closed**: report it and stop listening.
   - **Timeout, or a duplicate with no change in state**: nothing to do.
3. Unless the pull request is merged or closed, return to step 1.

## Ready to merge

The pull request is ready to merge when all of these hold:

- `reviewDecision` is `APPROVED`;
- a trusted reviewer other than the agent identity submitted an `APPROVED` review on the current head commit (its `commit_id` from `gh api repos/{owner}/{repo}/pulls/{number}/reviews` matches `headRefOid`), so an approval given before an `address` push does not count;
- every comment asking for a change has been addressed;
- at least one check exists, and every check passed or was skipped.

**Done when:** the pull request is merged or closed, or the user asks to stop.

## Stopping and restarting

- **One listener per pull request.** Every time `watch` starts on a pull request, whether from `open`, from the user, or by re-arming in step 3, first check for a listener already running on it. If one is running, keep it and start no other.
- **Stop on request.** When the user asks to stop watching, kill the listener by its task or process id and do not re-arm it.
- **Session end.** The listener dies with the session. To resume, run `watch` again: it reads the current state once attached, so nothing that happened in between is lost.
