---
description: >-
  Example code for the hasStation_getHtlcByHashLock JSON-RPC method. Complete
  guide on how to use hasStation_getHtlcByHashLock JSON-RPC in GetBlock Web3
  documentation.
---

# hasStation\_getHtlcByHashLock - Flop

Returns the hash time-locked contract (HTLC) record identified by its hash lock. FLOP uses HTLCs for atomic swaps between agents and settlement counterparties.

{% hint style="warning" %}
The parameter and response schema for `hasStation_getHtlcByHashLock` is inferred from the FLOP testnet's published method surface and standard Substrate conventions; the exact shape is not yet confirmed against the live GetBlock endpoint. Verify before relying on it.
{% endhint %}

{% hint style="info" %}
Available over the JSON-RPC (HTTP) interface (and WebSocket, which carries the same method set).
{% endhint %}

## Parameters

| Parameter | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| hashLock  | string | Yes      | 32-byte hash lock (hex) identifying the HTLC |

## Request

{% tabs %}
{% tab title="cURL" %}
{% code overflow="wrap" %}
```bash
curl --location --request POST 'https://shared.eu-central-1.getblock.io/<ACCESS-TOKEN>/' \
--header 'Content-Type: application/json' \
--data-raw '{
    "jsonrpc": "2.0",
    "id": "getblock.io",
    "method": "hasStation_getHtlcByHashLock",
    "params": [
    "0x9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
]
}'
```
{% endcode %}
{% endtab %}

{% tab title="Axios" %}
{% code title="example.js" %}
```javascript
const axios = require('axios');

const response = await axios.post('https://shared.eu-central-1.getblock.io/<ACCESS-TOKEN>/', {
    jsonrpc: '2.0',
    id: 'getblock.io',
    method: 'hasStation_getHtlcByHashLock',
    params: [
    "0x9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
]
}, { headers: { 'Content-Type': 'application/json' } });

console.log(response.data.result);
```
{% endcode %}
{% endtab %}

{% tab title="Request" %}
{% code title="example.py" %}
```python
import requests

response = requests.post(
    'https://shared.eu-central-1.getblock.io/<ACCESS-TOKEN>/',
    headers={'Content-Type': 'application/json'},
    json={
        'jsonrpc': '2.0',
        'id': 'getblock.io',
        'method': 'hasStation_getHtlcByHashLock',
        'params': [
    "0x9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
]
    }
)

print(response.json())
```
{% endcode %}
{% endtab %}

{% tab title="Rust" %}
{% code title="example.rs" %}
```rust
use reqwest::Client;
use serde_json::{json, Value};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::new();
    let response = client
        .post("https://shared.eu-central-1.getblock.io/<ACCESS-TOKEN>/")
        .json(&json!({
            "jsonrpc": "2.0",
            "id": "getblock.io",
            "method": "hasStation_getHtlcByHashLock",
            "params": [
    "0x9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
]
        }))
        .send().await?
        .json::<Value>().await?;
    println!("{}", response["result"]);
    Ok(())
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Response

```json
{
    "jsonrpc": "2.0",
    "id": "getblock.io",
    "result": {
        "hashLock": "0x9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
        "sender": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
        "recipient": "5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty",
        "amount": "1000000000000000000",
        "timelock": 1700000000,
        "state": "Active"
    }
}
```

## Response Fields

| Field     | Type    | Description                                            |
| --------- | ------- | ------------------------------------------------------ |
| hashLock  | string  | The HTLC hash lock (hex)                               |
| sender    | string  | SS58 address that opened the HTLC                      |
| recipient | string  | SS58 address that can claim with the preimage          |
| amount    | string  | Locked amount in the base unit (10^-18 FLOP)           |
| timelock  | integer | Unix time (or block) after which the sender can refund |
| state     | string  | HTLC state (e.g. Active, Claimed, Refunded)            |

## Use Cases

* **Atomic Swaps**: Resolve the on-chain HTLC backing a cross-party swap
* **Settlement**: Confirm lock terms before revealing a preimage
* **Agent Payments**: Inspect a pending inference-payment lock

## Error Handling

| Error                     | Message        | Description                                       |
| ------------------------- | -------------- | ------------------------------------------------- |
| -32602 / Invalid params   | Invalid params | Malformed or missing hash lock                    |
| -32603 / Internal error   | Not found      | No HTLC matches the supplied hash lock            |
| 403 / RBAC: access denied | Access denied  | The GetBlock access token is missing or incorrect |
