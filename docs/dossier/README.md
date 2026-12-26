# Token-Factory-Jump-OS source dossier

[Source revision](https://github.com/jumpstartscaling/Token-Factory-Jump-OS/commit/050ad370bf657ab941f0a607feccb85d13500ccc) · GitHub ID 1351633616

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 1,016 tracked paths at the checked commit. It contains 35 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Set default frontend query behavior](https://github.com/jumpstartscaling/Token-Factory-Jump-OS/blob/050ad370bf657ab941f0a607feccb85d13500ccc/rag/content-gen-pipeline-qdrant/frontend/src/index.js#L9-L9) — Retry a failed query once and avoid automatic refreshes when the window regains focus.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Set default frontend query behavior](https://github.com/jumpstartscaling/Token-Factory-Jump-OS/tree/050ad370bf657ab941f0a607feccb85d13500ccc/rag/content-gen-pipeline-qdrant/frontend/src) · [line 9](https://github.com/jumpstartscaling/Token-Factory-Jump-OS/blob/050ad370bf657ab941f0a607feccb85d13500ccc/rag/content-gen-pipeline-qdrant/frontend/src/index.js#L9-L9)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `565cda00697317c4d0a49a47de54a19fc4a112a1` and the count with 1,016 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 050ad370bf657ab941f0a607feccb85d13500ccc^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 050ad370bf657ab941f0a607feccb85d13500ccc | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read set default frontend query behavior
git show 050ad370bf657ab941f0a607feccb85d13500ccc:rag/content-gen-pipeline-qdrant/frontend/src/index.js | nl -ba | sed -n '7,11p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
