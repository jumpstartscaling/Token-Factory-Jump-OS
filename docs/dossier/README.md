# Token-Factory-Jump-OS source dossier

[Source revision](https://github.com/jumpstartscaling/Token-Factory-Jump-OS/commit/050ad370bf657ab941f0a607feccb85d13500ccc) · GitHub ID 1351633616

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 1,016 tracked paths at the checked commit. It contains 35 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Set default frontend query behavior](https://github.com/jumpstartscaling/Token-Factory-Jump-OS/blob/050ad370bf657ab941f0a607feccb85d13500ccc/rag/content-gen-pipeline-qdrant/frontend/src/index.js#L9-L9) — Retry a failed query once and avoid automatic refreshes when the window regains focus.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
