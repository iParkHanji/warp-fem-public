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

Eight hashed scripts of campaigns 03 to 13 no longer match (campaign 14 is in its own section at the end). This is accepted. In each of them only the path lines changed (plus one added line that defines the repository root from `__file__`, where a Python path needed it): a hard-coded absolute path to the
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

## Campaign 14

Records: `results/14/protocol.sha256`, `protocol-A1.sha256`, `protocol-A2.sha256`, unchanged. Each holds the hash of its protocol text and the hashes of the
`scripts/uq14_*` files as they were at that time (the scripts were amended between the records, so the three records name different versions of
`uq14_analyze.py`, `uq14_chart.py`, `uq14_inputs.py`, `uq14_phase2.sh` and `uq14_plan.py`).

- The three protocol texts (`results/14-protocol.md`, `14-protocol-A1.md`, `14-protocol-A2.md`) are byte-identical to the originals and match their records.
- In the private source, the A2 record matched every script except `uq14_chart.py`, which was rewritten after the hash for presentation only; the
  report discloses this (section "Chart edit after the hash"). The older records matched only the scripts that had not changed since (protocol: 7 of 12, A1: 8 of 12).
- In this release, 11 of the 12 scripts were edited so that they find the repository from their own location (and, in `uq14_digitize.py`, so that the scratch
  directory comes from `UQ14_SCRATCH` or the system temporary directory; in `uq14_chart.py` the docstring no longer names a private virtual environment).
  Only those path and docstring lines changed; no rule, threshold or formula. `uq14_logic.py` is byte-identical and matches every record that names it.
  Result against the A2 record: 1 of 12 matches (`uq14_logic.py`). Of the 11 that fail, `uq14_chart.py` already failed in the private source (disclosed post-hash edit);
  the other 10 failed only because of the path edits.

| File | In the A2 record | Private source now | This release |
|---|---|---|---|
| `scripts/uq14_analyze.py` | `92a5edf85e80d6b4d766bd2f5b76e7e13821d47f612263763c407425f2f36187` | `92a5edf85e80d6b4d766bd2f5b76e7e13821d47f612263763c407425f2f36187` | `7b37c2960396726f74494f165953266e0afc6ee32cc25ef0c225fb1d90bfea89` |
| `scripts/uq14_chart.py` | `e99e534dfd3c66b434c21189482dbeac09e9c38c26c3dad66f12514191009de9` | `7eee90518fc4f8021750f408a2d96b3c96ecef41d3ebb1f8211754efb76e976e` | `ab89c839aabe3bbe0a2f2bbef604f1a7ac874ca2940f0a1575726b70e957a63c` |
| `scripts/uq14_cheng.py` | `4a7058bfa87346a7fbeec88492f6c4ee78d7c5347159ae57565e39a2718ab4b8` | `4a7058bfa87346a7fbeec88492f6c4ee78d7c5347159ae57565e39a2718ab4b8` | `fdcbd84db21dfec59112921ec25d52ab26e4608a6a026276f25494b601f9990f` |
| `scripts/uq14_digitize.py` | `1fddfc3063a1fbe1ef211b9a678a06f84a17970b30b9383bf333a19c9810987d` | `1fddfc3063a1fbe1ef211b9a678a06f84a17970b30b9383bf333a19c9810987d` | `780e0f1099effc51e90e9db7c28938f872e3be5571220b90ff190b13b5ab3d13` |
| `scripts/uq14_hu.py` | `134560374236971ae3dfaca119e022aaab426ac9ada7b31948d89259b8ac702b` | `134560374236971ae3dfaca119e022aaab426ac9ada7b31948d89259b8ac702b` | `61d8bff43be77709fea08864168b50886050986b178e5399ddfa73200a7c2a9f` |
| `scripts/uq14_inputs.py` | `a0329e9912adccabcacc1b73eb0143b77d89a21e02dc103e6f6fff9889f0db8a` | `a0329e9912adccabcacc1b73eb0143b77d89a21e02dc103e6f6fff9889f0db8a` | `4f9a8a525cca69fb22e3c4571a435c1836e985803594a2007e533eed658dcf9a` |
| `scripts/uq14_logic.py` | `4d15974fcdfb637d0ad8bed1a0e68d60355de7b3b7cf98ce7de850f2b08deae3` | `4d15974fcdfb637d0ad8bed1a0e68d60355de7b3b7cf98ce7de850f2b08deae3` | `4d15974fcdfb637d0ad8bed1a0e68d60355de7b3b7cf98ce7de850f2b08deae3` |
| `scripts/uq14_phase2.sh` | `ea98f2f8a5416764ce4d22ec9ab75de9417f011d73a625a9dac6fe7485042152` | `ea98f2f8a5416764ce4d22ec9ab75de9417f011d73a625a9dac6fe7485042152` | `fb17bc4054918247e9c0569941d4311ae86426da2124d635b4d1c065e5881220` |
| `scripts/uq14_plan.py` | `1cbd9ed2934a77a4d731c7cde3eb77e068a0f961f6d7d350d50a8cdbab455446` | `1cbd9ed2934a77a4d731c7cde3eb77e068a0f961f6d7d350d50a8cdbab455446` | `70ef23410aa3222373e6f0f290798f7ecd83653e237f655e644b73afc0949f2a` |
| `scripts/uq14_pool.py` | `abdd21ac3d4b5f249facd0e4d720cbebabe16edecae1b7518190ddf546665399` | `abdd21ac3d4b5f249facd0e4d720cbebabe16edecae1b7518190ddf546665399` | `bd58e8ef9f521580241832247fee41f1228470d915d20b83ffaf89e82b02e750` |
| `scripts/uq14_verify.py` | `85b9d3cfafb043b4835660beaff4ba1487e31da868eb161fae172396edda2ca7` | `85b9d3cfafb043b4835660beaff4ba1487e31da868eb161fae172396edda2ca7` | `d599a989596db0b73ee1c79b64b05c2435dbabd23c2901574391c45b34cb7ff8` |
| `scripts/uq14_worker.py` | `a249b7e8ba32275c5ec6c29923e7fc6f7812cabdb7aefffde7e539e4649817a7` | `a249b7e8ba32275c5ec6c29923e7fc6f7812cabdb7aefffde7e539e4649817a7` | `4ea08ae29f02494c4a2f4b02f665d3e72f8bfefe1563ea09c9abb3d1d63bf1f2` |
