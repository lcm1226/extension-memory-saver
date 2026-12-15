# Repository operating instructions

This repository uses the Repository Operating Standard version declared in `.sot/bootstrap.yaml`.

## Repository-first cold start

1. Resolve live GitHub default branch and branch list.
2. Read `.sot/bootstrap.yaml` from the default branch; if absent, read the same path only from `sot/bootstrap`.
3. If neither exists, report `BOOTSTRAP_MISSING`; do not guess.
4. Validate repository identity, fallback, canonical branch, and declared SoT paths.
5. Read the declared AGENTS, manifest, SOT index, CURRENT_STATE, and ROADMAP from the canonical branch.
6. Reconcile them with live GitHub branch/PR/check/review mechanics before substantive planning or mutation.

## Authority and authorization

- live GitHub owns exact mechanics;
- bootstrap owns canonical-branch discovery and initial SoT paths;
- `.sot/manifest.yaml` owns machine-readable SoT mapping and managed-update opt-in policy;
- this file owns repository procedure and standing boundaries;
- `docs/SOT_INDEX.md` owns authority/lifecycle;
- `docs/CURRENT_STATE.md` owns current semantic state;
- `docs/ROADMAP.md` owns future ordering/acceptance intent;
- `.sot/verification.yaml` owns the repository-native verification declaration.

Same-class conflict is `SOT_CONFLICT`; local-only state is `LOCAL_UNPUBLISHED` or `UNVERIFIED`; material live-GitHub contradiction with CURRENT_STATE is `STATE_DRIFT`.

- The exact bootstrap declaration `UNVERIFIED` is a `PRE_ADOPTION` sentinel, not a ROS version. It never establishes version compatibility; adoption requires the actual trusted source declaration plus repository-bound bootstrap/manifest evidence and a deterministic structured authority snapshot whose digest is recomputed by the owner planner, plus fresh authorization.
- Version migration requires the trusted actual bootstrap `sourceVersion` to match the planner `fromVersion` and structured audit evidence before migration readiness.
- Keep tracked text valid UTF-8 and changes reviewable.
- Run the declared repository-native verification command `node .sot/ros-sot-verify.mjs` when it applies before reporting completion.
- Do not claim verification that was not actually executed.
- Do not commit, push, merge, delete branches, resolve review threads, manually run hosted Actions, perform private reads, or mutate external services without current authorization.
- Creating or modifying a workflow, or any commit/push known to trigger GitHub Actions automatically, counts as hosted Actions usage and requires fresh explicit authorization before the trigger-causing mutation. General implementation authorization does not imply approval to consume hosted Actions minutes or budget.
- Historical approvals and evidence are not automatically reusable authorization.

## Managed ROS update channel

- The selected owner Fleet onboarding profile prepares explicit managed-update pull_request opt-in. Registration and publication remain gated by actual current manifest, native verification, audit, approved App scope and protected policy.
- Only the exact current trusted manifest value `managed_update.mode: "pull_request"`, bound to the exact canonical head and manifest digest, may provide standing authorization for the managed-update coordinator to create a bounded ROS update branch, commit ROS-scoped migration changes allowed by a clean repository-bound audit, push the exact verified branch, and open an upgrade PR.
- Merging a first adoption or consent PR that enables `managed_update.mode: "pull_request"` with `merge_policy: "automatic_routine_updates"` consents to automatic merge of future eligible routine ROS updates. Closing the adoption PR declines consent. When mode is disabled, managed updates are disabled.
- Initial adoption and changes to managed-update consent or merge policy require a human-authorized exact merge. A running Fleet coordinator may merge its own routine update only under the ROS 2.21.0 managed-update contract and stronger repository rules. All other merges require separate exact authorization.
- Managed-update opt-in never authorizes branch deletion, fallback movement, provider/ruleset mutation, credentials, unrelated product/runtime mutation, source writeback, or external-service mutation.
- Managed-update opt-in never authorizes hosted GitHub Actions consumption. If the push or PR is known to trigger hosted Actions, or that fact cannot be established, stop until separate current authorization exists.
- A managed update requires a declared non-mutating repository-native verification command. Verification failure or inability to run blocks publication.

## Current state and history

- `docs/CURRENT_STATE.md` holds only what is true now, in four sections: Status, Blockers, Next, References. Overwrite stale lines; never append dated entries, run logs, test transcripts, receipt digests or superseded states. Keep it under 8 KB.
- History goes to `docs/HISTORY.md` (create it when first needed): one line per completed change, newest first, with the date and a commit or PR link. Do not read it at cold start unless the task needs past context.
- Update CURRENT_STATE in the same pull request as the change it describes, written as it will be true after merge. Add a separate post-merge documentation commit only when the merge outcome differs from what the pull request stated.
- Superseded detail may be deleted; Git history is the immutable record. Keep a one-line history entry only when it is still useful.
- Each current fact appears once in CURRENT_STATE. PR bodies, handoffs and reports that repeat it are not authoritative.
- Exact refs and PR/check/review state belong to live GitHub; cite a commit or PR only to identify the evidence for a current fact.
- Parallel canonical writer preflight: if another open pull request changes the same SoT files, finish or rebase on it first; never merge overlapping SoT edits blind.
- Merged or integrated is not the same as operating or accepted; state which one is true.
- A hosted workflow failure before any job starts is HOSTED_WORKFLOW_PRE_RUNNER_FAILURE; it is neither a test failure nor a PASS.

## Public exposure review

- Before first public exposure, confirm owner intent and inspect the refs/history, commit metadata and applicable PR/issue/attachment, wiki/Pages, Actions, release/package and LFS/submodule surfaces that will become public. Review secrets, personal/user data, private operational information and distribution rights. Current-tree scanning alone is insufficient.
- For an already-public destination, review the new diff/objects and changed public text/assets before their first public write. Reuse unchanged evidence; expand only for newly exposed content or materially invalidated evidence.
- For release assets, bind the exact source and build evidence to artifact name/size/digest, included runtime/dependencies/rights and exercised tests. After authorized publication, confirm public identity and anonymous download of the approved bytes. Report pending checks honestly; record signing/attestation status without assuming they are universally required.
- Keep redacted coverage/findings in existing approved evidence outside the exposed history; publish only a safe summary. Required unknowns, critical findings, stale bindings or missing authorization hold the affected publication. Record justified N/A and intentional public content explicitly.
- Recheck moving inputs and current authorization before the effect. A continuity verifier or scanner result is not complete exposure assurance or permission to publish. Known exposed credentials need authorized containment; no automatic history rewrite, deletion, visibility/security change or secret rotation.
