# Source of Truth Index

| Path | Authority |
| --- | --- |
| `.sot/bootstrap.yaml` | Canonical-branch discovery and initial SoT paths. |
| `.sot/manifest.yaml` | Machine-readable SoT ownership map and managed-update opt-in policy. |
| `AGENTS.md` | Procedure, scope, safety, and authorization boundaries. |
| `docs/SOT_INDEX.md` | Authority/lifecycle classification. |
| `docs/CURRENT_STATE.md` | What is true now: status, blockers, next step, references. Overwritten, not appended; 8 KB budget. |
| `docs/HISTORY.md` | Append-only history, one line per completed change (created when first needed). Not read at cold start. |
| `docs/ROADMAP.md` | Future ordering, dependencies, and acceptance intent. |
| `.sot/verification.yaml` | Repository-native verification declaration. |

Live GitHub owns exact refs and PR/check/review mechanics. Contracts/specs/code own detailed semantics, decisions own rationale and Git history is the immutable record of past states. Classify their actual paths here when present. History is never current authorization.
