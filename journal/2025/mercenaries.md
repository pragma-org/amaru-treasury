# Journal :: Mercenaries

## Preamble

| Maintainer(s)            | [Pi Lanningham][]                                                                                            |
| :----------------------- | ----------------------------------------------------------------:                                            |
| Owner's credential       | `97e0f6d6c86dbebf15cc8fdf0981f939b2f2b70928a46511edd49df2`                                                   |
| Treasury's script hash   | `877f57e0bdcc8167e984dee052d8dd7346effc08ff80a29b045e1a10`                                                   |
| Treasury's stake address | [`stake17xrh74lqhhxgzelfsn0wq5kcm4e5dmluprlcpg5mq30p5yqhgk7k8`][]                                            |
| Treasury's address       | [`addr1xxrh74lqhhxgzelf...3fkpz7rggqpymr9r`][]<br/>[`mercenaries@amaru`](https://pool.pm/$mercenaries@amaru) |
| Initial allocation       | ₳500,000                                                                                                     |
| Current balance          | ₳47.65 <br/> $0                                                                                              |

## Delivered Milestones

#### [Amaru Doctor][AmaruDoctor_2025_09_12]

##### [Milestone 1](https://ipfs.io/ipfs/QmZyqiVXY7oHNx5gJPdj7DBmzde3Vrapg8QouzSP2tidbE)

<details><summary>Node diversity workshop environment + storage traits analysis.</summary>

* [wip: adding otel read capabilities](https://github.com/jeluard/amaru-doctor/pull/52)
* [wip: update amaru dep; organize scroll](https://github.com/jeluard/amaru-doctor/pull/53)
* [wip: add DynamicList and OtelViewState for OTEL view models](https://github.com/jeluard/amaru-doctor/pull/54)
* [wip: add update fns for TraceGraph updating](https://github.com/jeluard/amaru-doctor/pull/55)
* [wip: add otel-based views](https://github.com/jeluard/amaru-doctor/pull/56)
* [feat: add pool render; pause emacs keybindings](https://github.com/jeluard/amaru-doctor/pull/57)
* [feat: add prometheus metrics reading](https://github.com/jeluard/amaru-doctor/pull/58)
</details>

#### [Haskell & Pallas CBOR Decoding][HaskellPallas_2025_10_20]

#### [Milestone 1](https://ipfs.io/ipfs/QmZ1gmXGesosFiwDTF597Qgc5o2QSZGAW5TsHqCnHUZUoH)

<details><summary>Analysis of the gaps between Haskell & Pallas CBOR codecs</summary>

* [Initial analysis](https://github.com/rrruko/pallas-primitives-codec-notes/commit/22ee6a23232ff8495eadc06d11066952ff3f3d0f)
* [Conway cost models](https://github.com/rrruko/pallas-primitives-codec-notes/commit/dc3cf273daee17ac8298cc4414600c8e8f202315)
* [Babbage notes](https://github.com/rrruko/pallas-primitives-codec-notes/commit/d8da20347729133f2f3a02be252d789b34954f80)
* [WIP Alonzo](https://github.com/rrruko/pallas-primitives-codec-notes/commit/75fe38d81ce0dde3b7cc0e7aaa40e15649f7a983)
</details>

## Transactions


| ID           | [`2d754e4d7244fae4dddef98f7516f8afdd8797baaf56186a1e2c7a0cd5c77c14`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                             `disburse` |
| Delta amount |                                                    -14,182.643956 USDM |
| Agreement?   |                                 [Amaru Doctor][AmaruDoctor_2025_09_12] |
| References   | [CON-55: Amaru Doctor M3](https://ipfs.io/ipfs/QmSBhpHUxLGkYF7WGYNvFzKsfEi4CYnizPffg1gnoHPZWY) |

Disbursement of $14,182.64 (via Crypto Accounting Group) as a partial payment of invoice CON-55 for _Amaru Doctor_ Milestone 3 (demo for the Cardano Summit and continued optimization). This payment exhausts the mercenaries treasury's USDM balance; the rest of CON-55 ($2,297.36) is paid from the consensus treasury ([`179aff5957`](https://explorer.cardano.org/tx/179aff5957627eea3777e2cf62f88868691a6cd9fa5e55243f7e5d0189c9cdb6)).

---

| ID           | [`082d44d69c3347dceceaad727889a1cb6f5c4dee5ea7026a8ebc38cd302b30b9`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                             `disburse` |
| Delta amount |                                                           -33,578 USDM |
| Agreement?   |                                      [Mercenary Scope][MercenaryScope] |
| References   | [CON-44: Mercenary Hourly 6-2025 - 11-2025](https://ipfs.io/ipfs/QmYjt7mT5XrTPmgbNx7UVBXx916ThpUZGNMikceAGNsYLn) |

Disbursement of $33,578 (via Crypto Accounting Group) in payment of invoice CON-44: hourly mercenary work from June to November 2025 (Raspberry Pi and miscellaneous).

---

| ID             | [`c05d3cffea09c5f4b2f8613ff8524c1c3c7aab82b88e57965c86dc0f34d8f2ed`][] |
| :------------- | -----------------------------------------------------:                 |
| Type           | `sweep`                                                                |
| Delta amount   | -400,000 ADA                                                           |
| Agreement?     | N/A                                                                    |

Sweeping of the ADA leftovers from 2025, back into Cardano's treasury.

---


| ID           | [`ee305cabe5526789a165983c415354ca82584ebdacdf9b0974f53d1a24fbaa9a`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                             `disburse` |
| Delta amount |                                                           -16,000 USDM |
| Agreement?   |             [Haskell & Pallas CBOR Decoding][HaskellPallas_2025_10_20] |
| References   | [Milestone 1 Invoice (redacted)](https://ipfs.io/ipfs/QmZ1gmXGesosFiwDTF597Qgc5o2QSZGAW5TsHqCnHUZUoH) |

Disbursement of 16,000 USDM from the mercenaries treasury in payment of invoice CON-35 from Sundae Labs (via Crypto Accounting Group), for Milestone 1: analysis of the gaps between the Haskell & Pallas CBOR codecs.

---

| ID           | [`a0382ad254a71c5b38d3accc669104c48742e953fd79306f8068f279aa0d4feb`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                             `disburse` |
| Delta amount |                                                           -16,480 USDM |
| Agreement?   |                                 [Amaru Doctor][AmaruDoctor_2025_09_12] |
| References   | [Milestone 1 Invoice (redacted)](https://ipfs.io/ipfs/QmZyqiVXY7oHNx5gJPdj7DBmzde3Vrapg8QouzSP2tidbE) |

Disbursement of 16,480 USDM from the mercenaries treasury in payment of invoice CON-39 from Sundae Labs (via Crypto Accounting Group), for the completion of _Amaru Doctor_ Milestone 1: node diversity workshop environment and storage traits.

---

| ID           | [`197b673435395a88fb8287cb5ac8ab23b2ea9721d63411208efd029f11aea93e`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                                    N/A |
| Delta amount |                                    +46.324004 ADA, +80,240.643956 USDM |
| Agreement?   |                                                                    N/A |

Execution of the previous 20 swaps, across 19 transactions at an average rate of 0.8024 USDM per ADA.

_Transactions:_ [`197b673435`](https://explorer.cardano.org/tx/197b673435395a88fb8287cb5ac8ab23b2ea9721d63411208efd029f11aea93e), [`cb1e330714`](https://explorer.cardano.org/tx/cb1e3307145f92624a79883f7c000f5c7bbcf1bf6711100805ad6d70fe799536), [`3166258424`](https://explorer.cardano.org/tx/31662584247a414b9c2ba6fa14dbd1ccd2f171159434c3f9dbf7ddd5824cfbff), [`39be77936e`](https://explorer.cardano.org/tx/39be77936e34ebfe09e31b8a198f6579766698c749a2a2c01abf65109012480d), [`a5b3f5f13d`](https://explorer.cardano.org/tx/a5b3f5f13dcb83a9c90bbfc437d3d5b22c9e947fe1981dc5fecd8bfdfc42be3c), [`c2bc22ecb7`](https://explorer.cardano.org/tx/c2bc22ecb73314a86b1504a3d79e52c431c77045032c747c9827edb9d7c70535), [`6c308922fa`](https://explorer.cardano.org/tx/6c308922fa8b86be4018a605205508c4932d44fd01da584690412bb0b904d67c), [`5a41eefcaa`](https://explorer.cardano.org/tx/5a41eefcaaf4653d3e0366ed74c98bdffad9f23c84d45274d4bf684219d70d38), [`329baf0694`](https://explorer.cardano.org/tx/329baf0694902ed7b3beebc17590e167003e91f7332292f184aaf7a90e997859), [`70ec6ef2b9`](https://explorer.cardano.org/tx/70ec6ef2b98c4aa1b7ba74fd087d448ce8667c35c5f0a8645fe56b6e49f59d16), [`3c2c617263`](https://explorer.cardano.org/tx/3c2c617263055e405ce946b60561b0e38f4876288cdc83d0678043fe8fa502b5), [`7e29f19dad`](https://explorer.cardano.org/tx/7e29f19dadc9fc5733c05b448c0330637829d1c6c1e568343e40b4eac2cbfd9b), [`86a23b7ea2`](https://explorer.cardano.org/tx/86a23b7ea28b0be25c48cdc150ab800bc061c20544793ac224188c7457fc09ff), [`dc92e302b6`](https://explorer.cardano.org/tx/dc92e302b6a1a9acfe376cdf23308a098b8625f5784975669023237573f965ac), [`eface4049b`](https://explorer.cardano.org/tx/eface4049beaed413ee945754bc986e94d3192ec6e2741de74a3698a7dc228dd), [`f3382f1880`](https://explorer.cardano.org/tx/f3382f18808ed3061742363e09d26093159fa7af52dd170abf093041942165d9), [`b250c7f660`](https://explorer.cardano.org/tx/b250c7f660ed9c56d6014bc6d74ac5bf69e4f20c66e76b6ece5b29f4e7c4e881), [`6b7a2aa701`](https://explorer.cardano.org/tx/6b7a2aa701636468b33ea9ae19d0df7a3c5fc772d346d843d0db94b0b5ed5a21), [`fb5491bd3a`](https://explorer.cardano.org/tx/fb5491bd3a3336806a63e187062c38faf5a0048afdd1d2ffa955e9fe3a304f61)

---

| ID           | [`3cf9f4f352cf918f1ae7255a8fbb3b61c7d68236e4f56d810d9dad7f11f211f4`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                               disburse |
| Delta amount |                                                           -100,000 ADA |
| Agreement?   |                                                                    N/A |

Disbursing funds into 20 separate swaps, each of 5k ADA for at least 4k USDM. This split minimizes slippage, while securing 32% of the budget in a stable fiat backed stablecoin.

---

| ID           | [`4619d0e401e15dcd2a5afa03e8bf5b73a8ff600b1ef41c71c819f82ad7d1be5f`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                                    N/A |
| Delta amount |                                     +1 mercenaries@amaru, +1.32317 ADA |
| Agreement?   |                                                                    N/A |

Minting a sub-handle NFT to facilitate tracking of the mercenaries treasury by external parties.

---

| ID           | [`dc67e79626a265ce808f1a7ca5fcfa5bdb0d7fb635691fc5bd82917930d8f266`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                             initialize |
| Delta amount |                                                           +500,000 ADA |
| Agreement?   |                                                                    N/A |

Withdrawal from the reward account of 500,000 ADA received by the treasury withdrawal governance action, and locked at the treasury smart contract.

---

| ID           | [`b6aaa5bdfec89b0c52c338842971b12f525625dcfc7e899b4c8ebb15f8a45857`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                           `initialize` |
| Delta amount |                                                                      0 |
| Agreement?   |                                                                    N/A |

Registering the treasury script as a stake credential, required to enable withdrawals from the treasury into it. The same transaction also publishes the treasury script in a UTxO which will be used later as a reference input to reduces the cost of future transactions.

---

| ID           | [`0729a234e4e12b945f06189ca479681e49ffcc116fb3713720bada72180fe27c`][] |
| :----------- | ---------------------------------------------------------------------: |
| Type         |                                                              `publish` |
| Delta amount |                                                                      0 |
| Agreement?   |                                                                    N/A |

Publishing the initial registry datum identifying the treasury script. This is needed to avoid circular dependencies between on-chain validators. In particular, we define the original set of permissions for the mercenaries scope as follows:

- **reorganize**: 1 signature from:
  - `97e0f6d6c86dbebf15cc8fdf0981f939b2f2b70928a46511edd49df2` (mercenaries)
- **disburse**: 3 signatures out of:
  - `7095faf3d48d582fbae8b3f2e726670d7a35e2400c783d992bbdeffb` (ledger)
  - `790273b642e528f620648bf494a3db052bad270ce7ee873324d0cf3b` (consensus)
  - `97e0f6d6c86dbebf15cc8fdf0981f939b2f2b70928a46511edd49df2` (mercenaries)
  - `f3ab64b0f97dcf0f91232754603283df5d75a1201337432c04d23e2e` (marketing)
- **sweep**: 3 signatures out of:
  - `7095faf3d48d582fbae8b3f2e726670d7a35e2400c783d992bbdeffb` (ledger)
  - `790273b642e528f620648bf494a3db052bad270ce7ee873324d0cf3b` (consensus)
  - `97e0f6d6c86dbebf15cc8fdf0981f939b2f2b70928a46511edd49df2` (mercenaries)
  - `f3ab64b0f97dcf0f91232754603283df5d75a1201337432c04d23e2e` (marketing)
- **fund**: disabled.

---

[Pi Lanningham]: https://github.com/Quantumplation

<!-- TODO: use explorer.cardano.org deeplink once it supports stake addresses -->

[`stake17xrh74lqhhxgzelfsn0wq5kcm4e5dmluprlcpg5mq30p5yqhgk7k8`]: https://cardanoscan.io/stakeKey/stake17xrh74lqhhxgzelfsn0wq5kcm4e5dmluprlcpg5mq30p5yqhgk7k8
[`addr1xxrh74lqhhxgzelf...3fkpz7rggqpymr9r`]: https://explorer.cardano.org/address/addr1xxrh74lqhhxgzelfsn0wq5kcm4e5dmluprlcpg5mq30p5yy80at7p0wvs9n7npx7upfd3htngmhlcz8lsz3fkpz7rggqpymr9r
[`197b673435395a88fb8287cb5ac8ab23b2ea9721d63411208efd029f11aea93e`]: https://explorer.cardano.org/tx/197b673435395a88fb8287cb5ac8ab23b2ea9721d63411208efd029f11aea93e
[`3cf9f4f352cf918f1ae7255a8fbb3b61c7d68236e4f56d810d9dad7f11f211f4`]: https://explorer.cardano.org/tx/3cf9f4f352cf918f1ae7255a8fbb3b61c7d68236e4f56d810d9dad7f11f211f4
[`dc67e79626a265ce808f1a7ca5fcfa5bdb0d7fb635691fc5bd82917930d8f266`]: https://explorer.cardano.org/tx/dc67e79626a265ce808f1a7ca5fcfa5bdb0d7fb635691fc5bd82917930d8f266
[`0729a234e4e12b945f06189ca479681e49ffcc116fb3713720bada72180fe27c`]: https://explorer.cardano.org/tx/0729a234e4e12b945f06189ca479681e49ffcc116fb3713720bada72180fe27c
[`b6aaa5bdfec89b0c52c338842971b12f525625dcfc7e899b4c8ebb15f8a45857`]: https://explorer.cardano.org/tx/b6aaa5bdfec89b0c52c338842971b12f525625dcfc7e899b4c8ebb15f8a45857
[`c05d3cffea09c5f4b2f8613ff8524c1c3c7aab82b88e57965c86dc0f34d8f2ed`]: https://explorer.cardano.org/tx/c05d3cffea09c5f4b2f8613ff8524c1c3c7aab82b88e57965c86dc0f34d8f2ed
[AmaruDoctor_2025_09_12]: https://ipfs.io/ipfs/QmQyaSb1hfyzEgSkNuDeNudiXn8uMSMbgTNUMkWEc4eMVc
[HaskellPallas_2025_10_20]: https://ipfs.io/ipfs/Qme5Nob2xDR5MVZqypNcMa9RfQBDp1UYQ1YGJREKXhRwhy
[`a0382ad254a71c5b38d3accc669104c48742e953fd79306f8068f279aa0d4feb`]: https://explorer.cardano.org/tx/a0382ad254a71c5b38d3accc669104c48742e953fd79306f8068f279aa0d4feb
[`ee305cabe5526789a165983c415354ca82584ebdacdf9b0974f53d1a24fbaa9a`]: https://explorer.cardano.org/tx/ee305cabe5526789a165983c415354ca82584ebdacdf9b0974f53d1a24fbaa9a
[`082d44d69c3347dceceaad727889a1cb6f5c4dee5ea7026a8ebc38cd302b30b9`]: https://explorer.cardano.org/tx/082d44d69c3347dceceaad727889a1cb6f5c4dee5ea7026a8ebc38cd302b30b9
[`2d754e4d7244fae4dddef98f7516f8afdd8797baaf56186a1e2c7a0cd5c77c14`]: https://explorer.cardano.org/tx/2d754e4d7244fae4dddef98f7516f8afdd8797baaf56186a1e2c7a0cd5c77c14
[`4619d0e401e15dcd2a5afa03e8bf5b73a8ff600b1ef41c71c819f82ad7d1be5f`]: https://explorer.cardano.org/tx/4619d0e401e15dcd2a5afa03e8bf5b73a8ff600b1ef41c71c819f82ad7d1be5f
[MercenaryScope]: https://ipfs.io/ipfs/QmP3nUiRGvyBWmzkoYHGsJiHQEXkMKrHypx199ts8gQBQd
