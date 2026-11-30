# Hash records in this release

Each campaign from 03 on has a protocol (and, for some, the scripts) hashed with SHA-256 before the comparison runs. The record
files are `results/*/*.sha256` and are unchanged. To remove the absolute paths of the author's machine from the code, and to leave out campaign 10, eight
hashed scripts had to be edited. They no longer match their records. Everything else still matches.

Check with, for example: `awk 'NF>=2 && length($1)==64 {print $1"  "$2}' results/11/protocol.sha256 | sha256sum -c -`

| Campaign (record) | Result of the check on this release |
|---|---|
| 03, 04, 05, 06, 07, 08 (protocol, amendment A1), 09 (protocol, stretch), 11 (protocol and its 10 scripts), 12 (protocol and its 6 scripts), 13 (protocol) | all match |
| 11B (`protocol.sha256`, `amendment-A1.sha256`) | all match except `scripts/gci_mesh.py` (in both records) |
| 13 (`scripts.sha256`) | none of the 7 scripts match |

Every hashed protocol and amendment (all `*-protocol*.md` and `*amendment*.md` files named in a record) still matches its recorded hash.

Eight hashed scripts no longer match. This is accepted. In each of them only the path lines changed (plus one added line that defines the repository root from `__file__`, where a Python path needed it): a hard-coded absolute path to the
author's machine was replaced by a path computed from the script's own location (`sys.path.insert(0, ...)`, `cd ...`). No rule,
threshold or formula was changed. `scripts/gci_mesh.py` is the one exception to "only path lines": in addition, the block that read
campaign 10's stored results was removed, because campaign 10 is not part of this release.

| File | SHA-256 recorded before the comparison | SHA-256 of the file in this release |
|---|---|---|
| `scripts/gci_mesh.py` | `755ca5e310da6cbb86e7a79fb2da3e7cfd291ac1f3608654db9c9e6e4c5269ee` | `dfae4fc79877d49177e528f05480ccd0a92a645210cd9fd19da12be491b7959a` |
| `scripts/twin13_common.py` | `12132b087a033045ed7c3c7b4db0867e9595ef3429c1c2cbe35a4185668d8345` | `fc24e4fe3e48e438fcd7fbb3af74d7f4c366ca35d5324349f1edffb6a86819f4` |
| `scripts/twin13_strategies.py` | `c5833ffcb94a93ba068f7cfd2284a26b671efd6d44df4d7aeb4a5e148d31ec21` | `298216392e22b3a89eb8fe9758f151b143d4683cf791165d31655cbc4d53008a` |
| `scripts/twin13_truth.py` | `6314370303f9e3d4864c862bf03ea9db853f2845d55e6a68840ea781d44f1068` | `ab111267475fdb21ebd20a528d08da717b38c3b2772da7a84f9b7371f5e34864` |
| `scripts/twin13_verdict.py` | `e1bf155ee0d230c1a3702ce27a7c3bf1dc92c4dbc5c75ead60bec4b4fe240f27` | `fb758ae7cb5d674c4621f508187a691fb4d304de76c3653951eedcffdaf95628` |
| `scripts/twin13_zero_noise.py` | `b0dda0823f837c8b7cad7078f2cba11ecb605a2683b73abd789b01ef7605e366` | `a57d3f53bd0b887a0e17d85d5c7462a2118c36180eb40138d8ebc21430fe7b2d` |
| `scripts/twin13_zshift.py` | `b7a6dfe433c7c69c7883327925bb98f817b98a84d8d7b2db656129d55e632318` | `4707e794e3a3ad902f8f0f2e53a71afdd2f1f8c694703f9746972281bb52e523` |
| `scripts/twin13_run.sh` | `2c07df0458a20a1b4a8a51f1a0efec82fb8eed020267a5527624bd86c2557f38` | `87124be06de7070a3109b28dd0268057bd77096e6585c85b0596f7d6a342461a` |
