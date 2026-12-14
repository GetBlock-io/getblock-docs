---
description: >-
  Example code for the vk_hash_ultraplonk JSON-RPC method. Complete guide on how
  to use vk_hash_ultraplonk JSON-RPC in GetBlock Web3 documentation.
---

# vk\_hash\_ultraplonk

Returns the hash of the registered UltraPlonk verifying key used by FLOP's Proof-of-Inference pipeline. Inference proofs submitted against the UltraPlonk proving system are checked against this verifying key.

{% hint style="warning" %}
The parameter and response schema for `vk_hash_ultraplonk` is inferred from the FLOP testnet's published method surface and standard Substrate conventions; the exact shape is not yet confirmed against the live GetBlock endpoint. Verify before relying on it.
{% endhint %}

{% hint style="info" %}
Available over the JSON-RPC (HTTP) interface (and WebSocket, which carries the same method set).
{% endhint %}

## Parameters

{% hint style="info" %}
This method takes no parameters; send an empty `params` array.
{% endhint %}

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
    "method": "vk_hash_ultraplonk",
    "params": []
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
    method: 'vk_hash_ultraplonk',
    params: []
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
        'method': 'vk_hash_ultraplonk',
        'params': []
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
            "method": "vk_hash_ultraplonk",
            "params": []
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
    "result": "0x756c747261706c6f6e6b00000000000000000000000000000000000000000000"
}
```

## Response Fields

| Field  | Type   | Description                                                   |
| ------ | ------ | ------------------------------------------------------------- |
| result | string | 32-byte hash (hex) of the registered UltraPlonk verifying key |

## Use Cases

* **Proof Verification**: Confirm an inference proof targets the registered UltraPlonk verifying key
* **Key Pinning**: Detect verifying-key rotation by hash change
* **PoI Integration**: Bind a prover's circuit to the on-chain verifier

## Error Handling

| Error                     | Message          | Description                                             |
| ------------------------- | ---------------- | ------------------------------------------------------- |
| -32601 / Method not found | Method not found | The UltraPlonk verifier is not enabled on this endpoint |
| -32603 / Internal error   | Internal error   | The node failed to read the verifying-key hash          |
| 403 / RBAC: access denied | Access denied    | The GetBlock access token is missing or incorrect       |
