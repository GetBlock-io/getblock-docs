---
description: >-
  Example code for the hasStation_checkHTLCStatus JSON-RPC method. Complete
  guide on how to use hasStation_checkHTLCStatus JSON-RPC in GetBlock Web3
  documentation.
---

# hasStation\_checkHTLCStatus - Flop

Returns the current status of a hash time-locked contract (HTLC) by its hash lock — whether it is active, claimed, refunded, or expired.

{% hint style="warning" %}
The parameter and response schema for `hasStation_checkHTLCStatus` is inferred from the FLOP testnet's published method surface and standard Substrate conventions; the exact shape is not yet confirmed against the live GetBlock endpoint. Verify before relying on it.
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
    "method": "hasStation_checkHTLCStatus",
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
    method: 'hasStation_checkHTLCStatus',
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
        'method': 'hasStation_checkHTLCStatus',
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
            "method": "hasStation_checkHTLCStatus",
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
        "status": "Active",
        "claimable": true,
        "refundable": false
    }
}
```

## Response Fields

| Field      | Type    | Description                                          |
| ---------- | ------- | ---------------------------------------------------- |
| hashLock   | string  | The HTLC hash lock (hex)                             |
| status     | string  | Lifecycle state (Active, Claimed, Refunded, Expired) |
| claimable  | boolean | Whether the recipient can currently claim            |
| refundable | boolean | Whether the sender can currently refund              |

## Use Cases

* **Swap Monitoring**: Poll an HTLC's lifecycle during a swap
* **Claim Gating**: Decide whether to reveal a preimage and claim
* **Refund Logic**: Detect when a timelock has elapsed for refund

## Error Handling

| Error                     | Message        | Description                                       |
| ------------------------- | -------------- | ------------------------------------------------- |
| -32602 / Invalid params   | Invalid params | Malformed or missing hash lock                    |
| -32603 / Internal error   | Not found      | No HTLC matches the supplied hash lock            |
| 403 / RBAC: access denied | Access denied  | The GetBlock access token is missing or incorrect |
