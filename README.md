# PR #10637 scenario evidence

Current PR source: `d37483c4d612827332229bac10264924ec2c6c9f`.
This evidence-only branch does not add files to the implementation PR.
No new test cases, real authorization, model calls, revoke or production action
were performed to prepare this publication.

## Current terminal interaction

![Current Shell interaction](current-oauth-shell.gif)

Initial question → default-browser selection → wait for authorization → secure
saving → answer. There is no Cosh account-confirmation page, native account
window or copy-link option. The real current macOS Shell runs in an 80×24 PTY
with its production renderer; the existing Core protocol fixture simulates the
browser/Exchange/save/model results. **No actual browser opened or live OAuth
request occurred in this GIF.** The earlier copy-link recording is not used.

- Current Shell SHA-256: `36570ba25ce55ce68120cd2f788fa44bd92510786dc76a829381738fde4b7feb`.
- GIF: 803×584, 13.65 seconds, 13 encoded frames, 121,097 bytes. Lossless
  optimization merges repeated frames with their original delays; resolution,
  visible pixels and playback timing are unchanged. The original 273-frame
  GIF was 4,796,738 bytes; reduction is **97.48%**. Decoded RGBA images match
  at every 0.01 second over the complete playback. No browser screenshot
  inserted, no pixel redaction and no new recording.
- Published GIF SHA-256: `d7ec841920dad24497cb2a29d3f09a5c5d4fe06776eab51029e1ac0726ab6b70`.
- Original GIF SHA-256: `1c8904fac880c0aae31fa3568c1b72b97a5fd653f7ad533d8155e6fd01f94a54`.
- Original cast SHA-256: `2af3b20962370406ebd0392c0399c120374e15a7c8c67d57833df8691bc7ae73`.
- One login task, one original-question continuation, zero confirmation events;
  exit 0, private HOME removed, zero owned processes remaining.
- The startup `/proc/self/cgroup` warning is retained, not concealed.

![First-use choices](current-oauth-picker.png)

## Current-head scenarios

All cases below already executed successfully on the exact current head in
[CI / Components run 46382356432](https://github.com/agentic-os-org/ANOLISA/actions/runs/46382356432).
The [selected test-result excerpts](current-ci-excerpts.txt) retain test names,
timestamps and original public job URLs. These are existing unit/protocol/PTY
tests, not real provider acceptance.

| Scenario | Verified assertion | Existing evidence |
| --- | --- | --- |
| First question and any-account login | No browser before selection; no separate account prompt; one original-question continuation | Raw OAuth `first_use_picker_does_not_start_browser_before_selection`, `first_use_private_oauth_task_any_account_completes_without_prompt`, `first_use_private_oauth_task_authorizes_once_and_resumes_original_question`; current GIF above |
| Configure another model | Selecting the other model completes the same original question once | Raw OAuth `first_use_configure_model_continues_original_question_once` |
| Cancel or reselect | Cancel does not send the question; reselect waits for task cleanup | Raw OAuth `first_use_oauth_cancel_retains_question_with_explicit_agent_retry_instructions`, `first_use_private_oauth_task_reselection_waits_for_cleanup` |
| Authorization/storage/permission failures | Safe categories and actionable messages; a known precommit failure is not presented as an unknown save | Raw OAuth `first_use_oauth_failure_keeps_safe_categories_and_actionable_guidance`, `first_use_oauth_known_precommit_failure_does_not_create_an_unknown_save_gate` |
| Unknown or late save | Read only the original commit reference; no business replay; Guide reopening retains the reference | Raw OAuth `first_use_oauth_unknown_commit_only_resolves_the_original_reference_without_replay`; Shell `cancellation_and_late_saving_use_the_final_commit_facts`, `late_done_during_failure_reports_the_saved_login_without_replaying`; Guide `oauth_unknown_commit_reference_survives_guide_management_reopening` |
| Background STS renewal | Refresh changes only the STS lease, not the saved slot; concurrent requests share one refresh; no failed-model replay | Core `refresh_success_only_updates_sts_and_never_rotates_the_slot`, `concurrent_requests_share_one_refresh_per_generation`, Provider `expired_sts_invalidates_and_the_next_request_refreshes_without_replay` |
| History and source isolation | Resume checks generation and local domain; foreign-domain history cannot be sent or compacted; legacy credential priority remains | Core `resume_requires_both_generation_and_local_domain`, `persisted_oauth_history_never_compacts_under_a_different_source`, `without_oauth_selection_legacy_priorities_are_unchanged` |
| Management and unsupported sessions | Management login sends no question; remote login is refused; untrusted endpoints cannot be used | Raw OAuth `management_private_oauth_task_authorizes_without_sending_a_question`, `remote_first_use_cancels_without_authorizing_or_sending`; Core `remote_session_cannot_start_browser_login`, `untrusted_endpoints_are_rejected_without_test_override` |

Public jobs: [fast checks](https://github.com/agentic-os-org/ANOLISA/actions/runs/46382356432/job/141726113007),
[raw CLI](https://github.com/agentic-os-org/ANOLISA/actions/runs/46382356432/job/141726113008),
[process](https://github.com/agentic-os-org/ANOLISA/actions/runs/46382356432/job/141726112993),
[shell host](https://github.com/agentic-os-org/ANOLISA/actions/runs/46382356432/job/141726113005),
[release build](https://github.com/agentic-os-org/ANOLISA/actions/runs/46382356432/job/141726113026).
All completed successfully. Skipped unrelated components are not counted as
passes. Green CI does not close the two logout findings listed in the PR.

## Historical real preproduction acceptance

The [sanitized readbacks](historical-pre-readbacks.json) are derived from the
original retained receipts, not newly rerun tests. They preserve original
input/binary identities and source-receipt SHA-256 hashes. Account suffixes,
private paths, request identifiers, credentials and message bodies are omitted.

Original source input: `b5f6a194fbcf96463de1c7e5ba74c7832f06aa4401995432b1d97a713b6e13af`.
Original macOS oauth-pre Core: `a3eb7b714afd45cca19cca3bfbda41d4770edc178c26a9db33a87c697543ae11`.
Capture dates: November 27–28, 2026. **These are not current-head live acceptance
or recordings of the current default-browser UI.** The old confirmation/copy
layers were removed later; their screenshots are intentionally not published
as the current flow.

| Historical scenario | Actual result | Scope limitation |
| --- | --- | --- |
| Isolated main-account first grant → STS → SSE | New login generation 1, account binding matched, exactly one successful provider completion with nonzero output usage | The original raw eight events were not archived; no exact `OK` or per-frame upstream proof claim |
| Isolated RAM first grant → STS → SSE | Matched owning account, generation 1, one request/completion, nonempty answer matching `OK`, `message_stop` and successful result | Exact original candidate only; not current-head live RAM revalidation |
| Same-account relogin | `waiting → saving → done`, generation 1→2, account unchanged, no confirmation event or model request | Original candidate and pre environment |
| Different-account candidate cancelled | First grant completed; EOF before old confirmation/commit; original state byte-identical; candidate model/revoke count zero; same original login renewed and streamed before and after cancellation | This was the original precommit cancellation point, not a claim that the current UI still has that page or that all token-family semantics are proven |
| Old complete candidate reads active state | Old binary read active state without modification or model dispatch; newer candidate then renewed and completed one answer | Frozen old candidate, not every formally released binary or all mixed-installation write/renew combinations |

The old full candidate's synthetic no-active-token schema1 read/write/upgrade
and native random-keyring-slot tests remain separate original evidence. Their
provisioned cases are not reported as executed by default CI.

## Publication boundaries

Only reviewed media, selected public CI test-result lines and whitelist-derived
boolean/count readbacks are published. No raw private transcript, login state,
authorization URL, refresh token, STS, signature header or internal-platform
link is included. Media was reviewed by the primary author; no independent
privacy-review or formal raw-package visual-acceptance claim is made.

Media derivation reports `raw_verified=false` and
`product_verdict=NOT_EVALUATED`; successful GIF encoding is not live acceptance.
Original failures, indexing gaps, test logins and source evidence remain private
and unchanged. No new product source or tests are added by this evidence branch.
