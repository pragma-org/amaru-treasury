# Journal :: Middleware Integrations

## Preamble

| Maintainer(s)            |                                                 [Pi Lanningham][] |
| :----------------------- | ----------------------------------------------------------------: |
| Owner's credential       |        `97e0f6d6c86dbebf15cc8fdf0981f939b2f2b70928a46511edd49df2` |
| Treasury's script hash   |        `fb44197b7926271de93bc700c23da35d9dd630743360cf0b6bddc71a` |
| Treasury's stake address | [`stake178a5gxtm0ynzw80f80rsps3a5dwem43swsekpnctd0wuwxs0hc220`][] |
| Treasury's address       |                     [`addr1x8a5gxtm0ynzw80...8sk67acudqhnwrjp`][] |
| Initial allocation       |                                                          ₳900,000 |
| Current balance          |                                                    ₳2<br/>$81,123 |

## Transactions

| ID           | [`4db5028135ac5c0bbb87eff11b6a52f1a7bc81c332af45e31eccba354eb9f8e3`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-12-16 |
| Type         |                                                             `disburse` |
| Delta amount |                                +81,123.123485 USDM, -697,975.41886 ADA |
| Agreement?   |                                                                    N/A |

**USDM/ADA swap**

Atomic swap of 81123.123485 USDM into the treasury for 697977.418860 ADA at 0.11740 USD/ADA less a 1.00% discount

_Justification:_ Swapping OTC 81,872.751232 USDM for ADA for Middleware scope

_Destination:_ Sundae Labs

---

| ID           | [`261635235ae018a0ac2621f23f70a9dafda6a52b3588ee02287f5de1f1ea982f`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-11-08 |
| Type         |                                                             `disburse` |
| Delta amount |                                             -29,000 USDM, -1.18956 ADA |
| Agreement?   |                                                                    N/A |

**Disburse USDM**

Send 29000 USDM to cover for the SPO contract in October and November

_Justification:_ Contingency reallocation

_Also involves:_ `ops_and_use_cases` (+29,000 USDM, +1.18956 ADA)

---

| ID           | [`559ac05b39826991026a9b011f0ce380d9b9919fbc0118ddce043e2185c6b556`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-11-06 |
| Type         |                                                             `disburse` |
| Delta amount |                                             -21,000 USDM, -1.18956 ADA |
| Agreement?   |                                                                    N/A |

**Disburse USDM**

Send 21000 USDM to cover for the Whitehacking contract in October

_Justification:_ Contingency reallocation

_Also involves:_ `network_compliance` (+21,000 USDM, +1.18956 ADA)

---

| ID           | [`17dfe1a7ae7282935bd1bff724c844c935591a784258361fa7f71db023a5f8cb`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-09-23 |
| Type         |                                                             `disburse` |
| Delta amount |                                       +50,000 USDM, -202,020.20202 ADA |
| Agreement?   |                                                                    N/A |

**USDM/ADA swap**

Atomic swap of 50000.000000 USDM into the treasury for 202020.202020 ADA at 0.25 USD/ADA less a 1.00% discount

_Justification:_ Swapping OTC 50,000 USDM for ADA for Middleware scope

_Destination:_ Sundae Labs

---

| ID           | [`9d5a5fd2c1ed9d3fb662e56e50859799e71bac78af43720d73f94aac4aae979a`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-04-17 |
| Type         |                                                           `initialize` |
| Delta amount |                                                           +900,000 ADA |
| Agreement?   |                                                                    N/A |

Initializing Amaru middleware treasury

Withdrawal of 900,000 ADA from the treasury's reward account into the treasury contract.

---

[Pi Lanningham]: https://github.com/Quantumplation

<!-- TODO: use explorer.cardano.org deeplink once it supports stake addresses -->
[`stake178a5gxtm0ynzw80f80rsps3a5dwem43swsekpnctd0wuwxs0hc220`]: https://cardanoscan.io/stakeKey/stake178a5gxtm0ynzw80f80rsps3a5dwem43swsekpnctd0wuwxs0hc220
[`addr1x8a5gxtm0ynzw80...8sk67acudqhnwrjp`]: https://explorer.cardano.org/address/addr1x8a5gxtm0ynzw80f80rsps3a5dwem43swsekpnctd0wuwxhmgsvhk7fxyuw7jw78qrprmg6anhtrqapnvr8sk67acudqhnwrjp

[`4db5028135ac5c0bbb87eff11b6a52f1a7bc81c332af45e31eccba354eb9f8e3`]: https://explorer.cardano.org/tx/4db5028135ac5c0bbb87eff11b6a52f1a7bc81c332af45e31eccba354eb9f8e3
[`261635235ae018a0ac2621f23f70a9dafda6a52b3588ee02287f5de1f1ea982f`]: https://explorer.cardano.org/tx/261635235ae018a0ac2621f23f70a9dafda6a52b3588ee02287f5de1f1ea982f
[`559ac05b39826991026a9b011f0ce380d9b9919fbc0118ddce043e2185c6b556`]: https://explorer.cardano.org/tx/559ac05b39826991026a9b011f0ce380d9b9919fbc0118ddce043e2185c6b556
[`17dfe1a7ae7282935bd1bff724c844c935591a784258361fa7f71db023a5f8cb`]: https://explorer.cardano.org/tx/17dfe1a7ae7282935bd1bff724c844c935591a784258361fa7f71db023a5f8cb
[`9d5a5fd2c1ed9d3fb662e56e50859799e71bac78af43720d73f94aac4aae979a`]: https://explorer.cardano.org/tx/9d5a5fd2c1ed9d3fb662e56e50859799e71bac78af43720d73f94aac4aae979a
