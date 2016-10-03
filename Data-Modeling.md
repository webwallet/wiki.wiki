## IOUs: Transaction Inputs

```js
{
  "hash": {...},
  "data": {
    "iss": "issued-in",  // issuer domain
    "sub": "subject",    // issuer address
    "aud": "audience",   // authorized claimers
    "amt": "amount",     // units to transfer
    "alw": "allowance",  // credit limit to transfer
    "cur": "currency",   // unit identifier
    "nce": "nonce",      // for replay attacks
    "ref": "reference",  // custom info
    "iat": "issued-at",  // creation date
    "nbf": "not-before", // valid from
    "exp": "expires"     // valid until
  },
  "sigs": [/*signatures*/]
}
```

## Transaction Records

```js
{
  "hash": {...},
  "data": {
    "amounts": {
      "currencyCode": "transactedAmount"
    },
    "credit": {
      "currencyCode": "creditVariation"
    },
    "easing": {
      "currencyCode": "supplyVariation"
    },
    "config": {
      // pointer to previous, or [configs]
    },
    "inputs": [
      // IOUs (min: 1)
    ],
    "outputs": [
      // (min: 2)
    ]
  },
  "sigs": [/*signatures*/]
}
```

## Outputs: Address State

```js
{
  "_tx": 0, // count
  "adr": "address",
  "amt": "amount",
  "bal": "balance",
  "cur": "currency",
  "lim": {
    "low": "lower-limit",
    "upp": "upper-limit"
  },
  "pre": {
    "idx": "output-index",
    "txn": "previous-transaction"
  }
}
```