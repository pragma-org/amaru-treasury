# Journal :: Contingency

## Preamble

| Maintainer(s)            | [Matthias Benkort][], [Paolo Veronelli][], [Pi Lanningham][], [Damien Czapla][] |
| :----------------------- | ------------------------------------------------------------------------------: |
| Owner's credential       |                                                          N/A (all scope owners) |
| Treasury's script hash   |                      `e6dbff09245eb89c4f583faaa428387e42c471f1868637a848602a4e` |
| Treasury's stake address |               [`stake178ndhlcfy30t38z0tql64fpg8ply93r37xrgvdagfpsz5nsttyvhp`][] |
| Treasury's address       |                                   [`addr1x8ndhlcfy30t38z...m6sjrq9f8qruq0ae`][] |
| Initial allocation       |                                                                      ₳4,057,000 |
| Current balance          |                                                                            ₳307 |

## Transactions

| ID           | [`68ec097ba1fc006f236d57450361f9a6577bf59f7a0b1c0259b30b4d3b03630e`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-06-12 |
| Type         |                                                             `disburse` |
| Delta amount |                                                      -3,851,692.83 ADA |
| Agreement?   |                                                                    N/A |
| References   | [Funding rationale](https://ipfs.io/ipfs/bafkreibfgoyo5jg3ufd3jeqg2mhjo5e2wdscfpfqqei3rkb7pmndj5mzem) |

**Contingency disburse**

Contingency redistribution to Core, Operations and Network treasuries in a single transaction.

_Justification:_ Agreed contract funding, existing and new: Core dev (2 FTE: Eric, Josh from Sundae and 0.5 FTE Roland), Ops (1 FTE PM Damien, 1 FTE SPO scope Arnaud, node diversity fixed costs), Network white-hat (Jon). Target market swap 0.167; surplus above accrues to the scopes.

_Destination:_ Core Development, Ops and Use Cases, Network Compliance treasury

_Also involves:_ `core_development` (+1,556,478.04 ADA), `ops_and_use_cases` (+1,397,011.2 ADA), `network_compliance` (+898,203.59 ADA)

---

| ID           | [`18d57a4f104df4cc776104ce626958e2110122392e4c4c7671edc8861b48452e`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-05-21 |
| Type         |                                                             `disburse` |
| Delta amount |                                                           -205,000 ADA |
| Agreement?   |                                                                    N/A |

**Contingency disburse**

Contingency disburse to Network Compliance treasury

_Justification:_ Funding Network Compliance to reach 425k USDM target

_Destination:_ Network Compliance treasury

_Also involves:_ `network_compliance` (+205,000 ADA)

---

| ID           | [`46c11538f39bce1e6d3bf1f9273f30b75b4eb094bbb5d121b76083eab0113d71`][] |
| :----------- | ---------------------------------------------------------------------: |
| Date         |                                                             2026-04-17 |
| Type         |                                                           `initialize` |
| Delta amount |                                                         +4,057,000 ADA |
| Agreement?   |                                                                    N/A |

Initializing Amaru contingency treasury

Withdrawal of 4,057,000 ADA from the treasury's reward account into the treasury contract.

---

[Matthias Benkort]: https://github.com/KtorZ
[Paolo Veronelli]: https://github.com/paolino
[Pi Lanningham]: https://github.com/Quantumplation
[Damien Czapla]: https://github.com/Dam-CZ

<!-- TODO: use explorer.cardano.org deeplink once it supports stake addresses -->
[`stake178ndhlcfy30t38z0tql64fpg8ply93r37xrgvdagfpsz5nsttyvhp`]: https://cardanoscan.io/stakeKey/stake178ndhlcfy30t38z0tql64fpg8ply93r37xrgvdagfpsz5nsttyvhp
[`addr1x8ndhlcfy30t38z...m6sjrq9f8qruq0ae`]: https://explorer.cardano.org/address/addr1x8ndhlcfy30t38z0tql64fpg8ply93r37xrgvdagfpsz5nhxm0lsjfz7hzwy7kpl42jzswr7gtz8ruvxscm6sjrq9f8qruq0ae

[`68ec097ba1fc006f236d57450361f9a6577bf59f7a0b1c0259b30b4d3b03630e`]: https://explorer.cardano.org/tx/68ec097ba1fc006f236d57450361f9a6577bf59f7a0b1c0259b30b4d3b03630e
[`18d57a4f104df4cc776104ce626958e2110122392e4c4c7671edc8861b48452e`]: https://explorer.cardano.org/tx/18d57a4f104df4cc776104ce626958e2110122392e4c4c7671edc8861b48452e
[`46c11538f39bce1e6d3bf1f9273f30b75b4eb094bbb5d121b76083eab0113d71`]: https://explorer.cardano.org/tx/46c11538f39bce1e6d3bf1f9273f30b75b4eb094bbb5d121b76083eab0113d71
