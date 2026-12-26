# caw source dossier

[Source revision](https://github.com/jumpstartscaling/caw/commit/5381f285c06ebc8285e1e50ded70d3dbe05dba28) · GitHub ID 1183373833

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 121 tracked paths at the checked commit. It contains 4 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Load an article and related reading](https://github.com/jumpstartscaling/caw/blob/5381f285c06ebc8285e1e50ded70d3dbe05dba28/server/index.mjs#L161-L161) — Use the article slug to fetch the article, then look up related reading and navigation links.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Load an article and related reading](https://github.com/jumpstartscaling/caw/tree/5381f285c06ebc8285e1e50ded70d3dbe05dba28/server) · [line 161](https://github.com/jumpstartscaling/caw/blob/5381f285c06ebc8285e1e50ded70d3dbe05dba28/server/index.mjs#L161-L161)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `3e8c2801c9f09c502538022a5a16b051353c69f0` and the count with 121 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 5381f285c06ebc8285e1e50ded70d3dbe05dba28^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 5381f285c06ebc8285e1e50ded70d3dbe05dba28 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read load an article and related reading
git show 5381f285c06ebc8285e1e50ded70d3dbe05dba28:server/index.mjs | nl -ba | sed -n '159,163p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
