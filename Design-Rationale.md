# Overview
## Context
### Technology
* **World Wide Web**
  * **URLs** for naming and addressing in an information space.
  * **HTTP** request-response protocol in a client-server model.
  * **REST** architectural style and [hypertext-driven constraint](http://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven).
* **Web Payments**
  * **402:**
[402 Payment Required](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) (reserved for future use).
  * **W3C:**
[Web Payments at the World Wide Web Consortium](https://www.w3.org/Payments/).
  * **Ads:** blocking, [replacement](https://brave.com/about_ad_replacement.html) and alternative revenue models.
* **Bitcoin Blockchain**
  * **Double-spending** prevention without a central authority.
  * **Proof-of-work** for providing security and immutability.
  * **Consensus** by building on top of the longest valid chain.

### Economics
* **Debt-based Currency**
  * **Fiat currency** is mostly [created by commercial banks](http://www.bankofengland.co.uk/publications/Documents/quarterlybulletin/2014/qb14q1prereleasemoneycreation.pdf) making loans.
  * **Currency equals debt** and would cease to exist if all debts were repaid.
  * **Fractional reserve lending** expands and contracts the currency supply.
* **Interest-bearing Credit**
  * **Opportunity cost** charged on a principal that did not exist before the loan.
  * **Perpetual inflation** needed to cover the interest not created with the principal.
  * **The growth imperative** to avoid defaulting on the interest or going bankrupt.
* **Mutual Credit Systems**
  * **Negative balances** represent debts that cancel out against positive balances.
  * **On-demand issuance** is enabled and constrained by negative balance limits.
  * **Self-regulating supply** that expands and contracts without accruing interest.

## Philosophy
* **Openness**
  * **Source:** code must be available to be copied, read, modified, shared and run.
  * **Access:** raw data and core functionality should be exposed for direct access.
  * **Publishing:** any participant must be able to launch a currency, royalty-free.
* **Ubiquity**
  * **Time:** currency should have no concept of business days or operating hours.
  * **Location:** must be reachable everywhere without geographical restrictions.
  * **Device:** computing can occur on any platform with support for cryptography.
* **Permissionless**
  * **Issuance:** every issuer must have complete control over the issuance policy.
  * **Interaction:** sending core requests should not require previous authentication.
  * **Innovation:** experimentation and integration with no bureaucratic procedures.
* **Neutrality**
  * **Origin:** no distinction should be made to favor or obstruct any currency issuer.
  * **Content:** all addresses, currencies and transactions must be treated equally.
  * **Purpose:** currencies must be censorship resistant regardless of their purpose.
* **Freedom**
  * **Speech:** using currency as a form of communication comparable to speech.
  * **Expression:** using currencies to express different forms of value and trust.
  * **Association:** easily joining or leaving contexts using a particular currency.

## Principles
* **Abstraction**
* **Uniformity**
* **Generalization**

## Requirements
* **Currency Agnostic**
* **Cryptographically Driven**
* **Publicly Auditable**

## Constraints
* **Zero Sum Arithmetic**  
 (Double-entry bookkeeping)
* **Source Traceability**  
 (Genesis. Issuance. Mixing)
* **Supply Transparency**  
 (Units. Volume. Credit.)

## Choices
* **IOU Clearing**
* **URL Naming**
* **JWS Format**

## Goals
* **Decentralization**
 * **Logical**  
Although the Bitcoin network is organizationally decentralized, it is still **logically centralized**. By contrast, the Web as an _information space_ is both organizationally and **logically decentralized**. WebWallet inherently aims to resemble the latter, so that wallet applications can run independently and maintain their own state as any other web application.
 * **Operational**  
Bitcoin is a decentralized currency because its transactions are processed without a central authority. However, **currency issuance is centralized** in the mining process. WebWallet makes a trade-off to favor **decentralized issuance** over decentralized clearing, just like the Web favors decentralized publishing over consensus-driven content curation.
 * **Database**  
(Distributed Hash Tables)
* **Interoperability**
* **Standardization**


# Protocol
## Primitives
* **Accounting**
 * **Addresses**
 * **Currencies**
 * **Transactions**
* **Cryptography**
 * **Hashes**
 * **Signatures**
 * **Puzzles**
* **Configuration**
 * **Statements**

## Structures
* **Hash Pointers**
* **Merkle Trees**
* **Block Chains**

## Algorithms
* **Clearing**
* **Bundling**
* **Auditing**

# Architecture
## Messaging
## Modularity
## Loose Coupling