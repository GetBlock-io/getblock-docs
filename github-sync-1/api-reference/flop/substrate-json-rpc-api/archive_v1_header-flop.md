---
description: >-
  Example code for the archive_v1_header JSON-RPC method. Complete guide on how
  to use archive_v1_header JSON-RPC in GetBlock Web3 documentation.
---

# archive\_v1\_header - Flop

Returns the header of a block by hash via the archive JSON-RPC (v1) API.

{% hint style="info" %}
Available over the JSON-RPC (HTTP) interface (and WebSocket, which carries the same method set).
{% endhint %}

## Parameters

| Parameter | Type   | Required | Description      |
| --------- | ------ | -------- | ---------------- |
| hash      | string | Yes      | Block hash (hex) |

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
    "method": "archive_v1_header",
    "params": [
    "0x8a1e6d2f0b7c4a9e3d5f1b8c2a6e4d0f9b3c7a5e1d8f2b6c4a0e9d3f7b1c5a2e"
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
    method: 'archive_v1_header',
    params: [
    "0x8a1e6d2f0b7c4a9e3d5f1b8c2a6e4d0f9b3c7a5e1d8f2b6c4a0e9d3f7b1c5a2e"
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
        'method': 'archive_v1_header',
        'params': [
    "0x8a1e6d2f0b7c4a9e3d5f1b8c2a6e4d0f9b3c7a5e1d8f2b6c4a0e9d3f7b1c5a2e"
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
            "method": "archive_v1_header",
            "params": [
    "0x8a1e6d2f0b7c4a9e3d5f1b8c2a6e4d0f9b3c7a5e1d8f2b6c4a0e9d3f7b1c5a2e"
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
        "parentHash": "0x...",
        "number": "0x26e3a9",
        "stateRoot": "0x...",
        "extrinsicsRoot": "0x...",
        "digest": {
            "logs": [
                "0x..."
            ]
        }
    }
}
```

## Response Fields

| Field          | Type   | Description              |
| -------------- | ------ | ------------------------ |
| parentHash     | string | Hash of the parent block |
| number         | string | Block number (hex)       |
| stateRoot      | string | State trie root          |
| extrinsicsRoot | string | Extrinsics trie root     |
| digest         | object | Consensus digest logs    |

## Use Cases

* **Header Reads**: Fetch a historical block header
* **Light Verification**: Check parent links and roots
* **Archive Traversal**: Walk the chain by parentHash

## Error Handling

| Error                     | Message        | Description                                       |
| ------------------------- | -------------- | ------------------------------------------------- |
| -32602 / Invalid params   | Invalid params | Malformed or missing block hash                   |
| -32603 / Internal error   | Unknown block  | No block matches the supplied hash                |
| 403 / RBAC: access denied | Access denied  | The GetBlock access token is missing or incorrect |
