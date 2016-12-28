# WebWallet Wiki

## Abstract

WebWallet is an **API specification** for creating currencies on the Web. The specification is built around the concept of *information about debts* in the form of [IOUs](https://en.wikipedia.org/wiki/IOU), and defines a publicly auditable data model in which all state transitions are driven by cryptographically signed messages that solve hash puzzles.

## Disclaimer

WebWallet is **NOT**:
- a browser-based wallet service that holds private keys on behalf of users.
- a cryptocurrency like Bitcoin (but enables the creation of multiple currencies).
- a blockchain like Ethereum's (though it uses the data structure internally).
- a platform for issuing assets (but a convention for keeping track of liabilities).
- a payment method like $£€¥₩ Pay/Wallet (but it can be used to build them).
- a currency exchange service (though it supports multi-currency transactions).
- a decentralized, peer-to-peer network (but follows the client-server model).

WebWallet is:
- a general-purpose, cryptographically-driven transaction processing tool for the Web.
- a currency-agnostic accounting model for creating abstract units of measurement.
- a specification for keeping accounts in logically decentralized information spaces.

## Concepts
- **IOU**  
A cryptographically signed document that acknowledges a debt and authorizes a transaction to clear it.
- **Transaction**  
A document that describes operations on numeric counters based on references to previous results and instructions to modify their values.
- **Counter**  
A data structure that contains properties of a numeric value, such as its unit of measurement and the constraints for modifying it.

## API Overview
**Transactions** and **IOUs** are the building blocks of WebWallet. Most interactions involve either creating transaction records in response to IOUs (e.g. issuing currency, transferring units) or retrieving values from existing records (e.g. check balance, transaction history). Accordingly, most API calls involve sending different payloads to the **/transaction** endpoint, or requesting specific properties from a **/transaction/...** record.  

### Endpoints  
- **/transaction**  
    ```
    POST /transaction HTTP/1.1
    Host: wallet.example.com
    Body: {IOU}
    ```  

- **/transaction/...**
    ```
    GET /transaction/... HTTP/1.1
    Host: wallet.example.com
    ```  

### Payloads  
- **IOUs**  
 * **Identifier**: cryptographic hash (algorithm, type, value).
 * **Instructions**: transaction source, destination, amount, currency.
 * **Authorization**: digital signatures (algorithm, value, public keys).

### Interactions

## Getting Started