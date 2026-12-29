# open-skydive source part 3 of 3

Reader-only branch. This branch contains no source code directly,
only part 3 of 3 of a split tar.gz archive of the source tree
(folder structure preserved under `open-skydive/`).

- Source repository: artlin760402/open-skydive
- Source commit: `1953f1ffddb3669dde3cd3bce843a74fdbc6b462`
- Archive: `open-skydive-source.tar.gz` (113690196 bytes)
- Archive SHA-256: `76417f1d9fe97238f0ccc4e6d3c648c1a154c6d99a8a706ca3b87da73fa1f320`
- This part: `source/open-skydive-source.tar.gz.part-ac` (29804116 bytes), branch `source-3`

## Reassemble

Download every part from branches `source-1` to `source-3`
into one directory, then:

```bash
cat open-skydive-source.tar.gz.part-* > open-skydive-source.tar.gz
sha256sum open-skydive-source.tar.gz   # must match the SHA-256 above
tar -xzf open-skydive-source.tar.gz     # restores open-skydive/ folder structure
```
