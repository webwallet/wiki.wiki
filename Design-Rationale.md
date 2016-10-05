# Overview
## Context
* **World Wide Web**
 * **URLs** for naming and addressing in an information space.
 * **HTTP** request-response protocol in a client-server model.
 * **REST** architectural style and hypermedia controls.
* **Web Payments**
 * **402**:
[402 Payment Required](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) (reserved for future use).
 * **W3C**:
[Web Payments at the World Wide Web Consortium](https://www.w3.org/Payments/).
* **Bitcoin Blockchain**
 * **Double-spending** prevention without a central authority.
 * **Proof-of-work** for providing security and immutability.
 * **Consensus** by building on top of the longest valid chain.

## Philosophy
* **Open**
* **Ubiquitous**
* **Permissionless**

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
* **Source Traceability**
* **Supply Transparency**

## Choices
* **IOU Clearing**
* **URL Naming**
* **JWS Format**

## Goals
* **Decentralization**
 * **Technical**  
Although the Bitcoin network is organizationally decentralized, it is still **logically centralized**. By contrast, the Web as an information space is both organizationally and **logically decentralized**. WebWallet inherently aims to resemble the latter, so that WebWallet providers can run independently and maintain their own state as any other web application.
 * **Operational**  
Bitcoin is a decentralized currency because its transactions are processed without a central authority. However, the **currency issuance is centralized** in the mining process. WebWallet makes a trade-off to favor **decentralized issuance** over decentralized clearing, just like the web favors decentralized publishing over consensus-driven content curation.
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