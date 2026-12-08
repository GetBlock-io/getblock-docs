---
description: >-
  Learn how to make use of Crypto AML through your API for wallet and
  transactions
---

# Run a check via API

GetBlock Crypto AML can also be accessed via API, which can be integrated directly into your codebase. It sends a wallet address or transaction hash and receives a JSON report containing a 0–100 risk score, supporting risk components, exposure composition, counterparties, and available attribution.

### Base URL:

```bash
https://services.getblock.io/v1/aml
```

### Endpoints

| Target      | Endpoint             | Coverage                                                               |
| ----------- | -------------------- | ---------------------------------------------------------------------- |
| Wallet      | `POST /wallet-check` | Screens the wallet across all supported assets on the selected network |
| Transaction | `POST /tx-check`     | Screens one selected asset transfer within a transaction               |
| Usage       | `GET /usage`         | Returns the account’s remaining AML checks; free                       |

Both check endpoints (`wallet-check` and `tx-check`):

* use bearer authentication;
* are billed per successful check from the account’s prepaid balance;
* return the report inside a `data` envelope;
* use the public GetBlock AML taxonomy rather than internal data-source labels.

The usage endpoint uses the same bearer authentication and `data` envelope, but it is free and does not consume checks. See [Checking remaining checks](run-check-via-api.md#checking-remaining-checks).

### Authentication

Create an API key in the GetBlock dashboard: [Dashboard → API Keys](https://account.getblock.io/settings/api-keys)

The API key identifies the account whose prepaid balance will be charged.

Include it in every request:

```http
Authorization: Bearer YOUR_API_TOKEN
Content-Type: application/json
```

### Supported networks

Network values are case-insensitive.

| Network      | Value | Transaction assets    |
| ------------ | ----- | --------------------- |
| Ethereum     | `eth` | `eth`, `usdt`, `usdc` |
| TRON         | `trx` | `trx`, `usdt`         |
| Bitcoin      | `btc` | `btc`                 |
| Litecoin     | `ltc` | `ltc`                 |
| Bitcoin Cash | `bch` | `bch`                 |

An unsupported network returns HTTP `400`:

```json
{
  "data": null,
  "error": "Supported networks: bch, btc, eth, ltc, trx"
}
```

### Screening a wallet

A wallet check covers the wallet’s overall exposure across every asset available for the selected network.

Use it to screen a counterparty before a transaction, during customer onboarding, or as part of an ongoing compliance review.

The wallet endpoint does not accept an `asset` or currency-tag parameter.

#### Request

```http
POST /wallet-check
```

```bash
curl -X POST "https://services.getblock.io/v1/aml/wallet-check" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "0x8589427373D6D84E98730D7795D8f6f8731FDA16",
    "network": "eth"
  }'
```

#### Response

{% code overflow="wrap" %}
```json
{
  "data": {
    "schemaVersion": "1.0",
    "overallRiskScore": 100,
    "breakdown": {
      "exposure": {
        "score": 82.4,
        "activityExposure": [
          {
            "category": "hacking",
            "share": 12.3
          },
          {
            "category": "userAccountCompromise",
            "share": 22.5
          },
          {
            "category": "stolenAssets",
            "share": 8.2
          }
        ],
        "complianceExposure": [
          {
            "category": "sanctionsExposure",
            "share": 11.5,
            "authorities": [
              {
                "authority": "UK",
                "share": 2.5
              },
              {
                "authority": "EU",
                "share": 3.5
              },
              {
                "authority": "UN",
                "share": 1.5
              }
            ],
            "authorityNotProvidedShare": 4
          },
          {
            "category": "jurisdictionalRiskContext",
            "share": 8,
            "details": [
              {
                "category": "sanctionsRestrictedJurisdiction",
                "share": 3
              },
              {
                "category": "fatfCallForActionJurisdiction",
                "share": 5
              }
            ]
          }
        ],
        "counterpartyExposure": [
          {
            "category": "decentralizedExchange",
            "share": 19.2
          },
          {
            "category": "centralizedExchange",
            "share": 7.2
          }
        ]
      },
      "externalReports": {
        "score": 75,
        "activityExposure": [
          {
            "category": "fraudulentSchemes",
            "share": 100
          }
        ]
      },
      "fatf": {
        "score": 100,
        "flags": [
          {
            "flow": "in",
            "category": "sanctionsExposure",
            "count": 5,
            "authorities": [
              "UN"
            ]
          },
          {
            "flow": "out",
            "category": "hacking",
            "count": 17
          }
        ]
      },
      "tokenFlags": {
        "score": 100,
        "flags": [
          {
            "category": "assetRestriction",
            "count": 1,
            "asset": "usdt"
          }
        ]
      }
    },
    "attribution": {
      "owners": [
        "Known service operator"
      ],
      "cluster": {
        "names": [
          "Exploit-related cluster"
        ],
        "score": 100,
        "activityExposure": [
          {
            "category": "hacking",
            "share": 100
          }
        ]
      },
      "assetRestrictions": [
        {
          "asset": "usdt"
        }
      ]
    },
    "reportId": "fa78dfdc-e69d-4bf6-a092-f824bbb24721"
  }
}
```
{% endcode %}

#### Reading a wallet report

<table data-search="false"><thead><tr><th>Field</th><th>Description</th></tr></thead><tbody><tr><td><code>schemaVersion</code></td><td>Version of the customer-facing GetBlock AML response schema. Use it when maintaining integrations that may need to support multiple schema versions.</td></tr><tr><td><code>overallRiskScore</code></td><td>The wallet’s headline risk score from <code>0</code> to <code>100</code>. Higher values indicate greater identified risk. Interpret it together with the breakdown and attribution.</td></tr><tr><td><code>breakdown.exposure</code></td><td>The wallet’s observed exposure profile, made up of the fields below.</td></tr><tr><td><code>breakdown.exposure.score</code></td><td>Risk score associated with the exposure component.</td></tr><tr><td><code>breakdown.exposure.activityExposure</code></td><td>Exposure to risky or illicit activity.</td></tr><tr><td><code>breakdown.exposure.complianceExposure</code></td><td>Sanctions, jurisdictional, regulatory, or compliance-related exposure.</td></tr><tr><td><code>breakdown.exposure.counterpartyExposure</code></td><td>Exposure associated with identified entity or service types.</td></tr><tr><td><code>breakdown.exposure.unclassifiedExposure</code></td><td>Exposure that could not be assigned to a named public category.</td></tr><tr><td><code>breakdown.externalReports</code></td><td>Risk supported by external reports or identified reports associated with the wallet. Has its own <code>score</code> and may include categorized exposure.</td></tr><tr><td><code>breakdown.fatf</code></td><td>Direct compliance-relevant flags associated with wallet interactions, returned in <code>flags</code>.</td></tr><tr><td><code>breakdown.fatf.flags[].flow</code></td><td>Direction of the flagged interaction: <code>in</code> or <code>out</code>.</td></tr><tr><td><code>breakdown.fatf.flags[].category</code></td><td>The public risk category.</td></tr><tr><td><code>breakdown.fatf.flags[].count</code></td><td>The reported amount or occurrence count.</td></tr><tr><td><code>breakdown.fatf.flags[].authorities</code></td><td>Identified sanctions authorities, when available.</td></tr><tr><td><code>breakdown.fatf.flags[].details</code></td><td>Reviewed details for grouped compliance categories, when available.</td></tr><tr><td><code>breakdown.tokenFlags</code></td><td>Reviewed restrictions associated with particular assets, such as an issuer restriction. This is not a per-token risk breakdown.</td></tr><tr><td><code>attribution.owners</code></td><td>Known entities to which the wallet has been attributed. Omitted when no reviewed owner attribution is available.</td></tr><tr><td><code>attribution.cluster.names</code></td><td>Known names of the wallet’s cluster.</td></tr><tr><td><code>attribution.cluster.score</code></td><td>Risk score assigned to the cluster.</td></tr><tr><td><code>attribution.cluster</code> exposure arrays</td><td>Categorized evidence associated with the cluster.</td></tr><tr><td><code>attribution.assetRestrictions</code></td><td>Reviewed asset restrictions associated with the wallet. Only supported and reviewed asset symbols are returned.</td></tr><tr><td><code>reportId</code></td><td>Unique identifier of the screening report. Store it alongside the customer, transaction, or compliance decision for audit and support purposes.</td></tr></tbody></table>

{% hint style="info" %}
A category’s `share` is its share of the exposure composition. It is not a risk score and is not the percentage by which that category increased `overallRiskScore`.
{% endhint %}

A wallet can have limited activity of its own while still carrying material risk because it belongs to an identified cluster.

#### Optional fields

The following fields are returned only when relevant data is available:

* exposure category arrays;
* `unclassifiedExposure`;
* `flags`;
* `owners`;
* cluster `names`;
* `assetRestrictions`;
* `authorities`;
* `details`;
* `reportId`.

Do not assume that every optional array will be present. A missing field means that the report has no public data for that field; it does not change the headline score.

### Screening a transaction

A transaction check evaluates one selected asset transfer within a transaction.

A single blockchain transaction can contain both native-asset and token transfers. These transfers may involve different counterparties and produce different risk results.

For example, an Ethereum transaction may contain both ETH and USDT transfers. Screening `eth` does not automatically screen its `usdt` transfer.

#### Request

```http
POST /tx-check
```

```bash
curl -X POST "https://services.getblock.io/v1/aml/tx-check" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "tx": "0x5c504ed432cb51138bcf09aa5e8a410dd4a1e204ef84bfed1be16dfba1b22060",
    "network": "eth",
    "asset": "usdt"
  }'
```

#### Request fields:

| Field     | Required | Description                                                                |
| --------- | -------- | -------------------------------------------------------------------------- |
| `tx`      | Yes      | Transaction hash: 64 hexadecimal characters, optionally prefixed with `0x` |
| `network` | Yes      | Blockchain network                                                         |
| `asset`   | No       | Asset transfer to screen; defaults to the network’s native asset           |

{% hint style="warning" %}
Explicitly provide `asset` for Ethereum and TRON transactions. If it is omitted, the API screens only the network’s native asset.
{% endhint %}

#### Response

```json
{
  "data": {
    "schemaVersion": "1.0",
    "riskScore": 100,
    "counterparties": {
      "in": {
        "0xac4cc4b68ea24bbfaac8fd127b67ed445accce22": 100
      },
      "out": {
        "0xa9d1e08c7793af67e9d92fe308d5697fb81d3e43": 10
      }
    },
    "activityExposure": [
      {
        "category": "hacking",
        "share": 20
      },
      {
        "category": "userAccountCompromise",
        "share": 15
      }
    ],
    "complianceExposure": [
      {
        "category": "sanctionsExposure",
        "share": 45,
        "authorities": [
          {
            "authority": "UK",
            "share": 15
          },
          {
            "authority": "EU",
            "share": 10
          },
          {
            "authority": "UN",
            "share": 10
          }
        ],
        "authorityNotProvidedShare": 10
      }
    ],
    "counterpartyExposure": [
      {
        "category": "decentralizedExchange",
        "share": 10
      }
    ]
}
```

#### Reading a transaction report

The headline number ranges from 0–100, with higher numbers indicating greater risk. It is `overallRiskScore` for wallets and `riskScore` for transactions.

<table data-search="false"><thead><tr><th>Field</th><th>Description</th></tr></thead><tbody><tr><td><code>riskScore</code></td><td>The transaction’s headline risk score from <code>0</code> to <code>100</code>.</td></tr><tr><td><code>counterparties.in</code></td><td>Addresses in the incoming value flow of the screened asset transfer. Each address is mapped to its risk score.</td></tr><tr><td><code>counterparties.out</code></td><td>Addresses in the outgoing value flow of the screened asset transfer. Each address is mapped to its risk score.</td></tr><tr><td><code>activityExposure</code></td><td>Exposure to risky or illicit activity.</td></tr><tr><td><code>complianceExposure</code></td><td>Sanctions, jurisdictional, regulatory, or compliance-related exposure.</td></tr><tr><td><code>counterpartyExposure</code></td><td>Exposure associated with identified entity or service types.</td></tr><tr><td><code>unclassifiedExposure</code></td><td>The share of exposure not assigned to a named public category. It stays visible to keep the exposure composition complete, but internal or unreviewed classification names are not returned.</td></tr></tbody></table>

Each entry in an exposure array contains a public `category` and its `share` of the transaction’s exposure composition.

{% hint style="info" %}
The transaction response does not currently repeat the submitted `tx`, `network`, or `asset`. Store the request context together with the response if it is required for audit records.<br>
{% endhint %}

### Checking remaining checks

Use the usage endpoint to see how many AML checks your account has left, for example before you run a batch of screenings or to alert your team before the balance runs out.

The request is read-only and free: it does not consume a check.

#### Request

```http
GET /usage
```

The endpoint takes no query parameters and no request body.

```bash
curl -X GET "https://services.getblock.io/v1/aml/usage" \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

#### Response

```json
{
  "data": {
    "meter": "aml.screen",
    "granted_units": 1000,
    "remaining_units": 742,
    "reserved_units": 3
  }
}
```

#### Response fields:

| Field                  | Type    | Description                                                 |
| ---------------------- | ------- | ----------------------------------------------------------- |
| `data.meter`           | String  | Usage meter of AML checks; always `aml.screen`              |
| `data.granted_units`   | Integer | Checks granted by the account’s active AML packages         |
| `data.remaining_units` | Integer | Checks still available for new requests                     |
| `data.reserved_units`  | Integer | Checks currently in progress that have not yet been charged |

{% hint style="info" %}
If the account has no active AML package, `granted_units`, `remaining_units`, and `reserved_units` are all `0`.
{% endhint %}

### Errors

| HTTP status | Body                                                           | When                              |
| ----------- | -------------------------------------------------------------- | --------------------------------- |
| `401`       | `{"error":"Missing or invalid Authorization header"}`          | No `Authorization: Bearer` header |
| `401`       | `{"error":"Invalid API key"}`                                  | Unknown or expired API key        |
| `403`       | `{"error":"API key has been revoked"}`                         | The API key has been revoked      |
| `429`       | `{"error":"..."}`                                              | Rate limit exceeded               |
| `503`       | `{"error":"Service temporarily unavailable, try again later"}` | Temporary outage; retry later     |

### Rate limit

Each API key can send up to 12 requests per second, with a burst of 24. The limit is shared across `usage`, `wallet-check`, and `tx-check`.

### Important interpretation rules

1. Use `overallRiskScore` for wallet reports and `riskScore` for transaction reports.
2. Read the supporting components and attribution before making a decision.
3. Do not treat an exposure `share` as a risk score or model weight.
4. Do not calculate the headline score by averaging category shares.
5. A category may represent grouped evidence from several internal sources.
6. `unclassifiedExposure` means that exposure exists but is not assigned to a named public category.
7. Missing optional fields do not mean that the entire check failed.
8. Store `reportId` when it is present.
