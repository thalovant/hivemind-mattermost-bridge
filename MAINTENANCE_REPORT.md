# Maintenance report: hivemind-mattermost-bridge

## 2026-12-16 – Loopback client floor

Codex verified both published constructors and raised the e2e extra to 1.2.0a1. The runtime floor is unchanged.

## 2026-12-16 – Dedicated container home

Codex reproduced the pin failure, implemented explicit identity provisioning for
the single-user image and added regression coverage for a fresh home and a
restart. The new test failed before the change and passed afterwards. No secret
or server key is supplied by the image. The platform's key path stays unchanged.

## 2026-12-16 – Exercise real reply routing

Codex generated these changes. The loopback client uses an application-specific
identity in the temporary HiveScope home. The loopback and container responders now
return a reply with the agent as source. The production Noise key mount is unchanged.

Python 3.14 passed all 181 tests locally, including the threaded follow-up and
rejected credentials. The separate container integration test runs on GitHub.

## 2026-11-15 - Removed the per-file author/date/motive headers

Rationale: the workspace owner withdrew the per-file author/date/motive header convention (hard rule: no such header anywhere). Removed the header line (and the blank line after it) from every file that carried one, 14 files in this change; and removed the rule that every Markdown file starts with such a header line from `AGENTS.md`. No code, behaviour or documentation content changed; only the header lines.

Verification: a case-insensitive `git grep` for the header keyword (the two words "last" and "edit" joined by a space) finds nothing after the change; `git diff --stat` shows deletions only.

### Transparency report

- **AI model**: Claude Sonnet 5.5 (Claude Code).
- **Actions taken**: ran a script that deletes the header line (plain, in `<!-- -->` or `/* */` comments, or marked as a previous header) and the blank line that followed a leading header; edited this report and AUDIT.md.
- **Oversight**: requested by the owner; the diff was reviewed as deletions only; CI runs on the pull request.



## 2026-11-03: docs refresh against the platform's state

- **What:** QUICK_FACTS counts 181 tests (it still said 168, the count before the PR #2 review-body fixes). FAQ: the managed deployment mounts both identity keys (Noise and RSA), and the operator reads `token_rejected` whatever the exit status. AUDIT section 1: where the operator runs the bridge, the allow-list cannot be empty and DMs are denied. SUGGESTIONS.md: "Key on the termination message" done in the operator (hivemind-k8s-operator#121 reads `token_rejected`, whatever the exit status); "Platform integration" done by the operator's generic bridge spec (#121), with the Mattermost connector entry (env names, channel id pattern) in review in thalovant-api#467; "Require https://" points at the same API change. No code change.
- **Checked:** the env names and the channel pattern against thalovant-api#467's `catalog/catalog.yaml` (`chat_apps: mattermost`) and `operator_lib/bridge_manager.py` on hivemind-k8s-operator `main` `0072076`; version `0.3.0` and the entry point still match.
- **Verification:** `python -m pytest tests -q` with `.[test,e2e]` (Python 3.13; HOME pointed at an empty directory so ovos-config's file watcher has little to watch on this host): 181 passed.
- **Transparency report:** AI model Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code; compared these docs with the code, the operator and the API sources and edited all five maintainer files (CodeRabbit on PR #3: every change updates each); no human review yet.

## 2026-11-03: CodeRabbit review-body comments on pull request #2

These were in the review bodies ("Follow-up Comments"), not in threads.

- **Major, `_reply` (5db3068c L675-684):** a reply was authorised with the `channel_type` from the hub's context; with `dm_policy=allow` a context that called an unlisted public channel `D` or `G` got past `allowed_channels`. `_reply` now asks `may_reply`: a listed channel, or the type Mattermost gave on a post the bridge forwarded from it (`_seen_channels`, bounded by `SEEN_CHANNEL_MEMORY`); a channel not seen since start only when there is no list and DMs are allowed. The hub's type now only picks the `@asker` prefix for a channel the bridge has not seen. Tests: four in `tests/test_bridge.py` (AUDIT R4).
- **Minor, `speak` (5db3068c L783-791):** a split reply checks `_sender_stop` before each part. Test: `tests/test_replies.py::test_no_part_of_a_split_reply_is_posted_once_stopping_began`.
- **Docstring (5a69dc9c L173-178):** `allowed_channels` and `dm_policy` describe a listed DM as answered whatever its type, and the DM policy as applying to unlisted DMs only.
- **Verification:** the five new tests that check changed behaviour failed before the change (the real-DM test passed before and after); `python -m pytest tests -q` (ovos-config file watcher off): 181 passed; ruff clean.
- **Transparency report:** AI model Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code; applied three automated review-body comments, the code ones with tests; no human review yet.

## 2026-11-03: CodeRabbit on pull request #2

- **Retry-After as an HTTP date** (thread `PRRT_kwDOVg5F3s6y_TFL`): `retry_after` (`mattermost_bridge/mattermost.py`) read only numbers, so a 429 that named its retry time as a date waited the 1 s default and could spend all three tries before that time. It now counts until a future date; a past, current or unreadable value falls through to `X-Ratelimit-Reset`, then to `DEFAULT_RETRY_AFTER`; `_post` still caps the wait at `RATE_LIMIT_MAX_WAIT`. Tests: `tests/test_replies.py::test_a_retry_after_http_date_alone_counts_until_that_time` (6 cases, date only), `::test_a_past_date_falls_back_to_the_reset_header`.
- **QUICK_FACTS retry count** (thread `PRRT_kwDOVg5F3s6y_TFP`): "tried up to 3 times (retried at most twice)", as `docs/configuration.md` already said.
- **Verification:** the 7 new tests fail against the previous `mattermost.py`; `python -m pytest tests -q` (ovos-config's file watcher off, no inotify watches left on this host): 175 passed; `ruff check --isolated --select F,E9 .` clean.
- **Transparency report:** AI model Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code; applied both automated review comments with tests; no human review yet.

## 2026-11-03: adversarial review of `main` (`2a45629c`)

**Why:** the fork's PR #1 was merged without an automated review; the bridge runs as a managed pod (read-only root, uid 10001, secrets as files). Reviewed for secrets, TLS, redirects, reply injection, allow-list bypasses, loops, reconnects, readiness, rate limits, memory, long messages and shutdown, against the chat-bridge contract and the Telegram fork.

**Changes** (branch `fix/review-2026-11-03`, one commit each; AUDIT.md "Fixed in the review" R1-R7)

1. `78a4c2d` The websocket token is never sent after a handshake redirected to another host (`websocket_host`; R1).
2. `841c71b` Replies: mentions in the hub's text broken so nothing pings `@channel`/`@all`/`@here`/people, Markdown images escaped (`defuse_reply`); one allow-list check both ways (`may_answer`), listed group DMs answered (R2-R4).
3. `2ae06c1` Replies queued off the hub's thread and posted by one paced sender thread, bounded at 100, 429 retried after `Retry-After`, long replies split (16383 characters, at most 4 posts), queued replies drained on stop (R5).
4. `fd57e3e` Reconnect waits jittered; warning for an `http://` server URL that is not loopback (R6, R7).
5. Docs: AUDIT (review section, open findings, sections 3 and 6 closed), SUGGESTIONS, QUICK_FACTS, FAQ, `docs/configuration.md`, this report.

Checked and left as is: no secret in any log line, exception message or argument (REST errors carry method, endpoint and status; websocket errors type and library message, with no token); only `token_rejected` is written to the termination log; TLS verified for REST and websocket (one CA source); REST redirects not followed; bots, webhooks, plugins and system posts dropped before anything else; edits, deletes and reactions are not `posted` events and are ignored; the bridge never joins a channel; the allow-list is by channel id, so a rename changes nothing; thread-root cache bounded (1024); SIGTERM handled as PID 1; `/readyz` false when either the hub handshake or the websocket is down.

**Verification**

- `python -m pytest tests -q` with `.[test,e2e]`, Python 3.12: 168 passed (121 non-e2e before). This host has no inotify watches left, so the run used a wrapper that disables ovos-config's file watcher (as in the first report); CI needs none.
- Every new test was run with its fix reverted and failed (redirect: 4; reply safety: 9; sender: each of split, pacing, 429, wait cap, bound and drain gutted in turn made `tests/test_replies.py` fail).
- `ruff check --isolated --select F,E9 .`: clean.
- Not run locally: `tests/integration/run.sh` against a real Mattermost server and the image smoke test (CI runs both on the pull request). The redirect check and `defuse_reply` were tested against the local stand-in and the mention rules of the server's parser as read, not against a real server's notifications.

**Transparency report**

- **AI model:** Claude Opus 5.5 (`claude-opus-5-5`), in Claude Code.
- **Actions taken:** reviewed the code; wrote the fixes, the tests and these document changes; ran the test suites and the revert/mutation checks.
- **Oversight:** asked for by the repository owner through a session lead; the pull request is left open for human review, not merged.

## 2026-11-03: Thalovant fork

**Branches:** `main` made from upstream `dev` (`8d006eb`) and set as the default; the `dev` mirror deleted. Upstream's other branches (`master`, `release-*`, feature branches) are left as they were.

**Changes** (each its own commit on `feat/managed-bridge`, oldest first)

1. Mattermost client rewritten on the REST v4 API and the websocket with a bot access token (`mattermost_bridge/mattermost.py`), replacing mattermostdriver: the old listener crashed on Python 3.12+, did not verify the websocket's TLS certificate and never reconnected (AUDIT.md "Fixed" 1-3). Channel allow-list, DM policy (`auto`/`allow`/`deny`), mention gating with bot threads, per-person sessions (default), replies in the question's thread, posts by bots/webhooks/plugins ignored, `/healthz` and `/readyz`, settings from the environment and `*_FILE`, `token_rejected` + exit 78 on a refused token, no message text or token in any log. `--mail`, `--pswd`, `--tag`, `MMostBot` and `examples/echobot.py` removed. Tests rewritten against a local Mattermost stand-in; the e2e suite runs the real bridge with a real loopback hub.
2. Image: built from this checkout, uid 10001, `HOME=/home/bridge`, entrypoint without arguments, read-only root; `wait-for-creds.sh` removed; SIGTERM handled (PID 1).
3. CI: upstream workflows (alpha and stable release to PyPI, image push to upstream's registry, gh-automations test and label workflows) removed; `.github/workflows/ci.yml` added like the Telegram fork's (tests on 3.12 and 3.14 with the e2e extra, ruff `F,E9`, image smoke test including a read-only start, and on `main` only: push `:sha-<commit>`, cosign keyless sign and verify pinned to `ci.yml@refs/heads/main`, then `:latest`), plus an `integration` job running `tests/integration/run.sh` against `mattermost-preview` pinned by digest; publishing waits for it.
4. `tests/integration/`: the built image against a real Mattermost server and a real hub, scripted.
5. Token check every 60 s (`_watch_token`): the real-server run showed that a revoked token leaves the websocket open and silent, so the bridge went deaf while ready (two earlier passes had only won a race between the next post and the revocation).
6. Docs set: README, `docs/` (index, setup, configuration, operator-setup, examples), QUICK_FACTS, FAQ, AUDIT, SUGGESTIONS, this report; AGENTS.md gets the fork section and repo rules for the new design.

**Rationale:** run the bridge as a managed workload, the same contract as the Telegram and Discord forks: no secrets in process arguments, nothing anyone wrote in the logs, nothing forwarded that was not addressed to the bot, probes a platform can use, a refused token reported as such.

**Verification**

- `python -m pytest tests -q` with `.[test,e2e]`: 123 passed on Python 3.12 and on 3.14 locally; CI `test (3.12)` and `test (3.14)` green on the pull request. Local runs used a wrapper that disables ovos-config's file watcher, because this host had no inotify watches left; CI needs none.
- Mutation pass: 17 behaviours gutted one at a time (periodic token check, allow-list, DM policy, mention stripping, bot-thread lookup, hello before reading, token check after a failed login, readiness on a dropped socket, thread in replies, bot posts skipped, hub-down drop, per-person sessions, TLS verification, websocket logger level, strict booleans, empty allow-list, termination message): each made a test fail.
- `ruff check --isolated --select F,E9 .`: clean.
- Image built locally with podman: `--help` answers; runs as uid 10001; refuses to start without the URL or the token and names the variable, on a read-only root; on a read-only root with tmpfs at `/tmp` and `~/.config/hivemind` it builds the bridge and resolves the Noise key to `/home/bridge/.config/hivemind/unnamed-node_noise.key`. Against a loopback hub and a stand-in server, with the pod's mounts (read-only Noise key, credentials and token files) it answered a mention, wrote `token_rejected` and exited 78 on a wrong token, and logged none of the question, the answer or the token.
- `tests/integration/run.sh` against Mattermost 12.0.1 (`mattermost/mattermost-preview`) and a real hivemind-core hub: 21/21 checks passed (read-only, uid 10001, no secret in the arguments, `/healthz`, `/readyz`, mention answered top level, thread mention answered in the thread, reply under the bot's answer answered without a mention, unmentioned post, other channel and DM ignored, hub never heard the ignored posts, one session per person per channel, nothing sensitive logged, revoked token -> exit 78 + `token_rejected`, restart with the kept Noise key accepted, SIGTERM -> exit 0 in about 2 s).
- CI on the pull request: `test (3.12)`, `test (3.14)` and `integration` (21/21 with docker on the GitHub runner, Mattermost 12.0.1 pinned by digest) passed on the first run; `smoke` failed because `docker run ... --help | grep -q` broke the pipe under `pipefail` (grep stops reading at the first match). Writing the help to a file did not fix it; making each check print what it saw showed the real cause: `docker run --read-only` (unlike podman's) has no writable `/tmp`, and ovos-config's lock needs one at import (AUDIT.md section 11). The smoke run now mounts a tmpfs at `/tmp`, as the platform does.
- Not verified: a production Mattermost server behind a reverse proxy, a deployment by the platform, the publish steps (they run only on `main`).

**Transparency report**

- **AI model:** Claude Opus 5.5 (`claude-opus-5-5`), in Claude Code.
- **Actions taken:** wrote the Mattermost client, the bridge changes, the CLI, the image changes, the CI workflow, the tests (unit, e2e, integration) and these documents; ran the test suites, the mutation pass, the local image checks and the real-server integration run.
- **Oversight:** directed by the repository owner through a session lead (fork, fix, follow the Telegram fork's contract, prove it against a real Mattermost server); no human code review yet.
