<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/header-still.webp"><img src="assets/header.webp" alt="Kıvanç Beşer, Senior Software Engineer. Event-driven backend systems." width="100%"></picture>

I have been building backend systems since 2016, for banks, mobility companies and iGaming. My main tools are Java, Spring Boot, Quarkus and Kafka. Outside work I build open-source payment controls for AI agents on Stellar.

Based in Malta. &nbsp;[Portfolio and CV](https://kivancbeser.github.io/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/kivancenesbeser/) &nbsp;·&nbsp; [Email](mailto:info@coinstamp.me)

## Experience

| Years | Company | Work | Stack |
| :-- | :-- | :-- | :-- |
| 2026⁠–⁠now | **Bally's Interactive** | Real-time player engagement | Java 21, Spring Boot, Kafka |
| 2023⁠–⁠2026 | **eCabs** | Reactive services for ride-hailing | Java, Quarkus, PostgreSQL |
| 2022⁠–⁠2023 | **Mercedes-Benz** | Enterprise applications | Java, Spring |
| 2021⁠–⁠2022 | **ING** | Commercial credit services | Java, Spring Boot |
| 2020⁠–⁠2021 | **Softtech (İşbank)** | International banking | Java, Spring Boot |
| 2017⁠–⁠2020 | **TEB (BNP Paribas)** | Treasury and payments | Java EE, PL/SQL |
| 2016⁠–⁠2017 | **KoçSistem** | Business applications | ASP.NET MVC, SQL Server |

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/kivancbeser/stellar-agent-treasury"><img src="assets/treasury.jpg" alt="Stellar Agent Treasury, checking a payment against each limit" width="100%"></a>
<br><br><b><a href="https://github.com/kivancbeser/stellar-agent-treasury">Stellar Agent Treasury</a></b>
<br>Several AI agents pay from one account. A smart contract enforces each agent's limit and the budget they share.
<br><br>Rust, Soroban, JavaScript &nbsp;·&nbsp; <a href="https://stellar-agent-treasury.vercel.app">Live</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/kivancbeser/hybrid-pq-signer"><img src="assets/signer.jpg" alt="Hybrid PQ Signer dashboard" width="100%"></a>
<br><br><b><a href="https://github.com/kivancbeser/hybrid-pq-signer">Hybrid PQ Signer</a></b>
<br>Adds post-quantum approval to existing Stellar smart accounts. Policy contract, account scanner and SDK.
<br><br>Rust, Soroban, JavaScript &nbsp;·&nbsp; <a href="https://hybrid-pq-signer.vercel.app/">Live</a>
</td>
</tr>
</table>

Both run on Stellar testnet and have not been audited. The [evidence map](https://github.com/kivancbeser/stellar-agent-treasury/blob/main/docs/full-orbit/EVIDENCE-MAP.md) links each claim to its code, tests and transactions.

In five recorded races, two agents each asked for 1 USDC at the same moment with $1.05 left in the shared budget. Each time the contract let one payment through and refused the other. From the first race: [paid](https://stellar.expert/explorer/testnet/tx/6eba9fd65303cc51fec129ca84132fb4b966a44ea745a4efbc5e842d2a313bf8), [refused](https://stellar.expert/explorer/testnet/tx/4715e839452685d720dacf0daeff26118d5500a90bcc163d145e4fb6677e16a6). [All ten transactions](https://github.com/kivancbeser/stellar-agent-treasury/blob/main/docs/full-orbit/REVIEW-PACKAGE.md#five-shared-budget-races).

Also:

- [Product Passport](https://stellar-product-passport.vercel.app): product ownership and transferable warranties on Stellar testnet
- [TokenScope](https://tokenscope-one.vercel.app): crypto market research with transparent scoring
- [Suivora](https://github.com/kivancbeser/Suivora): shared class records for teachers, in French and Turkish

## Open source

Merged contributions to [Stolla](https://github.com/stolla-labs/stolla/pull/659), [LumenMap](https://github.com/lumenmap/lumenmap/pull/719), [Accensa](https://github.com/accensa/accensa-contracts/pull/1252) and [OpenMind OM1](https://github.com/OpenMind/OM1/pull/2107). [Full list](https://github.com/search?q=author%3Akivancbeser+is%3Apr+is%3Amerged+-user%3Akivancbeser&type=pullrequests).

I also work with proof-of-stake validators through [Coinstamp](https://coinstamp.me/).
