---
description: >-
  Example code for the archive_v1_hashByHeight JSON-RPC method. Complete guide
  on how to use archive_v1_hashByHeight JSON-RPC in GetBlock Web3 documentation.
---

# archive\_v1\_hashByHeight - Flop

Returns the block hash(es) at a given height via the archive JSON-RPC (v1) API. More than one hash can be returned when forks exist at that height.

{% hint style="info" %}
Available over the JSON-RPC (HTTP) interface (and WebSocket, which carries the same method set).
{% endhint %}

## Parameters

| Parameter | Type    | Required | Description             |
| --------- | ------- | -------- | ----------------------- |
| height    | integer | Yes      | Block height to resolve |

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
    "method": "archive_v1_hashByHeight",
    "params": [
    2547881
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
    method: 'archive_v1_hashByHeight',
    params: [
    2547881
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
        'method': 'archive_v1_hashByHeight',
        'params': [
    2547881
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
            "method": "archive_v1_hashByHeight",
            "params": [
    2547881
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
    "result": [
        "0x8a1e6d2f0b7c4a9e3d5f1b8c2a6e4d0f9b3c7a5e1d8f2b6c4a0e9d3f7b1c5a2e"
    ]
}
```

## Response Fields

| Field  | Type  | Description                                |
| ------ | ----- | ------------------------------------------ |
| result | array | Block hashes (hex) at the requested height |

## Use Cases

* **Height Lookup**: Resolve a height to its canonical block hash
* **Fork Inspection**: Enumerate competing blocks at a height
* **Archive Traversal**: Drive header/body reads from a height

## Error Handling

| Error                     | Message        | Description                                       |
| ------------------------- | -------------- | ------------------------------------------------- |
| -32602 / Invalid params   | Invalid params | Height is missing or not a valid number           |
| -32603 / Internal error   | Internal error | The node failed to resolve the height             |
| 403 / RBAC: access denied | Access denied  | The GetBlock access token is missing or incorrect |
