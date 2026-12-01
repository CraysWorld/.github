# Find the published CRAYS versions

The shared Member application and the public Club website have separate release histories. Their currently observed successful Amplify releases on **1 December 2026** are:

| Application | Branch and successful job | Source commit |
| --- | --- | --- |
| Shared Member preview | preview · 117 | [bf8fbd0a](https://github.com/CraysWorld/crays-web/commit/bf8fbd0a0d1da5fd085bce9591b8433e70a140b4) |
| Public Club preview | preview · 84 | CodeCommit 2a883d35233190eba5c9c929d53765e3f574324a |
| Public Club production | production · 15 | CodeCommit 369646213d3fb7f846c870b054c64d85712d0259 |

The shared Member assembly is retained on [crays-web/preview](https://github.com/CraysWorld/crays-web/tree/preview). The [qualified source snapshots](https://github.com/CraysWorld/crays-web/tree/a4afeea6e86c5d479f0f36a280588f5ea34f4c93/release-snapshots/20261201) retain original Club, Member, Gym and Chuck code alongside Nostr, Memory and Chuck source archives. Their manifests distinguish published-release inputs from staged corrections. The [current source map](https://github.com/CraysWorld/crays-web/blob/a4afeea6e86c5d479f0f36a280588f5ea34f4c93/source-closure/20261201/member117/README.md) follows all fourteen declarations in the actual Member116 composition, including the later Personal, Club, Member, Common and Nostr selections. It retains the historical base as a separate record. The [source coverage record](https://github.com/CraysWorld/crays-web/blob/main/docs/SOURCE_CLOSURE_CURRENT.json) identifies verified contents and remaining exact-source gaps. These repositories are private; their access controls remain unchanged.

The [machine-readable version map](https://github.com/CraysWorld/crays-web/blob/main/DEPLOYED_VERSIONS_CURRENT.json) links the immutable deployment/source identities and records the observation limits. A successful deployment identifies a published build; it does not certify complete preferred source for every backend or artifact-only overlay, nor a complete customer-flow acceptance. The production descriptor names craysclub.com and www.craysclub.com; direct live-page retrieval was unavailable through the web-reading tool, so a fresh live-domain byte comparison is not claimed.

[Understand CRAYS](https://github.com/CraysWorld) · [Component map](https://github.com/CraysWorld/crays-platform/blob/main/docs/component-inventory.md) · [Repository guide](repositories.md)
