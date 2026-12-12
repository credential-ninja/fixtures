# fixtures
Public test fixtures, served with GitHub Pages

## upgrade-pq

`did:webvh:QmYZ5drAshvLM6XsuEWBSvXg337TNrngmNjUvzsfM17QV1:credential-ninja.github.io:fixtures:upgrade-pq`

A `did:webvh` DID upgraded from v1.0 to v1.1, then moved to post-quantum
signatures. It targets the v1.1 draft in
[decentralized-identity/didwebvh#325](https://github.com/decentralized-identity/didwebvh/pull/325)
at commit `96d817eb915ed71411b5bd9b033860e1ca44a0fb`, which builds on #324.
That draft is not final, so this log may stop being valid as it changes.

| Version | `method` | Proof | Parameters set |
|---|---|---|---|
| 1 | `did:webvh:1.0` | `eddsa-jcs-2022` | `updateKeys` with one Ed25519 key |
| 2 | `did:webvh:1.1` | `eddsa-jcs-2022`, by the v1.0 update key | `nextKeyHashes` with the ML-DSA-44 key hash |
| 3 | `did:webvh:1.1` | `mldsa44-jcs-2024` | `nextKeyHashes` with the ML-DSA-65 key hash |
| 4 | `did:webvh:1.1` | `mldsa65-jcs-2024` | none, so the ML-DSA-65 key stays authorized |

There is no ML-DSA-87 entry: `mldsa87-jcs-2024` is still pending in the draft.
Ed25519 proofs identify the key as `did:key:<multikey>#<multikey>`. ML-DSA
proofs use `did:key:<multikey>#vm`, as in
[w3c-ccg/did-key-spec#78](https://github.com/w3c-ccg/did-key-spec/pull/78).
This departs from #325, which writes `did:key:<multikey>#<multikey>` for every
key type, in anticipation of v1.1 adopting the `#vm` form.

The folder holds `did.jsonl`, `did.json` (the parallel `did:web` document) and
`seeds.db`, an Askar store with every key, encrypted with a passkey that is not
published.
