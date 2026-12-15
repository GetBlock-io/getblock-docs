---
description: >-
  Example code for the aggregate_statementPath JSON-RPC method. Complete guide
  on how to use aggregate_statementPath JSON-RPC in GetBlock Web3 documentation.
---

# aggregate\_statementPath - Flop

Returns the aggregation path (Merkle-style inclusion proof) for a statement that has been aggregated on FLOP. Used to prove a single statement's inclusion in an aggregated commitment.

{% hint style="warning" %}
The parameter and response schema for `aggregate_statementPath` is inferred from the FLOP testnet's published method surface and standard Substrate conventions; the exact shape is not yet confirmed against the live GetBlock endpoint. Verify before relying on it.
{% endhint %}

{% hint style="info" %}
Available over the JSON-RPC (HTTP) interface (and WebSocket, which carries the same method set).
{% endhint %}

## Parameters

| Parameter | Type   | Required | Description                                               |
| --------- | ------ | -------- | --------------------------------------------------------- |
| statement | string | Yes      | 32-byte statement hash (hex) to locate in the aggregation |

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
    "method": "aggregate_statementPath",
    "params": [
    "0x1f1e1d1c1b1a191817161514131211100f0e0d0c0b0a09080706050403020100"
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
    method: 'aggregate_statementPath',
    params: [
    "0x1f1e1d1c1b1a191817161514131211100f0e0d0c0b0a09080706050403020100"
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
        'method': 'aggregate_statementPath',
        'params': [
    "0x1f1e1d1c1b1a191817161514131211100f0e0d0c0b0a09080706050403020100"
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
            "method": "aggregate_statementPath",
            "params": [
    "0x1f1e1d1c1b1a191817161514131211100f0e0d0c0b0a09080706050403020100"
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
        "root": "0xa1b2c3d4e5f6071829304152637485960a1b2c3d4e5f60718293041526374859",
        "index": 3,
        "path": [
            "0x0101010101010101010101010101010101010101010101010101010101010101",
            "0x0202020202020202020202020202020202020202020202020202020202020202"
        ]
    }
}
```

## Response Fields

| Field | Type    | Description                                             |
| ----- | ------- | ------------------------------------------------------- |
| root  | string  | Aggregated commitment root the path proves inclusion in |
| index | integer | Leaf index of the statement within the aggregation      |
| path  | array   | Sibling hashes from leaf to root (hex)                  |

## Use Cases

* **Proof Inclusion**: Prove a statement was aggregated under a published root
* **Verification**: Reconstruct the root from the leaf and path
* **Light Clients**: Verify aggregated statements without full state

## Error Handling

| Error                     | Message        | Description                                       |
| ------------------------- | -------------- | ------------------------------------------------- |
| -32602 / Invalid params   | Invalid params | Malformed or missing statement hash               |
| -32603 / Internal error   | Not found      | Statement is not part of any aggregation          |
| 403 / RBAC: access denied | Access denied  | The GetBlock access token is missing or incorrect |
