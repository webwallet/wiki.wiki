## IOUs

```js
{
  "data": {
    "iss": "issued-in", // IOU service domain
    "sub": "subject", // issuer of the IOU
    "aud": "audience", // authorized to claim the IOU
    "amt": "amount", // units to transfer
    "alw": "allowance", // credit limit to transfer
    "cur": "currency", // unit identifier
    "nce": "nonce", // for replay attacks
    "ref": "reference", // custom info
    "iat": "issued-at", // creation date
    "nbf": "not-before", // valid from
    "exp": "expires" // valid until
  }
}
```

## Transactions

```js
{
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
  }
}
```