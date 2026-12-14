---
description: >-
  Example code for the bitswap_v1_get JSON-RPC method. Complete guide on how to
  use bitswap_v1_get JSON-RPC in GetBlock Web3 documentation.
---

# bitswap\_v1\_get - Flop

Fetches a content-addressed block by its CID over the node's Bitswap (IPFS-style) interface. FLOP uses content addressing for off-chain inference artifacts referenced on-chain.

{% hint style="warning" %}
The parameter and response schema for `bitswap_v1_get` is inferred from the FLOP testnet's published method surface and standard Substrate conventions; the exact shape is not yet confirmed against the live GetBlock endpoint. Verify before relying on it.
{% endhint %}

{% hint style="info" %}
Available over the JSON-RPC (HTTP) interface (and WebSocket, which carries the same method set).
{% endhint %}

## Parameters

| Parameter | Type   | Required | Description                                    |
| --------- | ------ | -------- | ---------------------------------------------- |
| cid       | string | Yes      | Content identifier (CID) of the block to fetch |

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
    "method": "bitswap_v1_get",
    "params": [
    "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi"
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
    method: 'bitswap_v1_get',
    params: [
    "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi"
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
        'method': 'bitswap_v1_get',
        'params': [
    "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi"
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
            "method": "bitswap_v1_get",
            "params": [
    "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi"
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
    "result": "0x0a0d48656c6c6f2c20466c6f702118"
}
```

## Response Fields

| Field  | Type   | Description                              |
| ------ | ------ | ---------------------------------------- |
| result | string | Hex-encoded bytes of the requested block |

## Use Cases

* **Artifact Retrieval**: Fetch an inference input/output referenced on-chain by CID
* **Content Addressing**: Resolve CIDs to raw block bytes
* **Data Availability**: Pull validator-hosted content for verification

## Error Handling

| Error                     | Message         | Description                                       |
| ------------------------- | --------------- | ------------------------------------------------- |
| -32602 / Invalid params   | Invalid params  | Malformed or missing CID                          |
| -32603 / Internal error   | Block not found | No block is available for the CID                 |
| 403 / RBAC: access denied | Access denied   | The GetBlock access token is missing or incorrect |
