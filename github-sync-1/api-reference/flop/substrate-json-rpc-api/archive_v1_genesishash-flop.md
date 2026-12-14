---
description: >-
  Example code for the archive_v1_genesisHash JSON-RPC method. Complete guide on
  how to use archive_v1_genesisHash JSON-RPC in GetBlock Web3 documentation.
---

# archive\_v1\_genesisHash - Flop

Returns the genesis block hash via the modern Substrate archive JSON-RPC (v1) API. Equivalent to the chain's fixed genesis constant.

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
    "method": "archive_v1_genesisHash",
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
    method: 'archive_v1_genesisHash',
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
        'method': 'archive_v1_genesisHash',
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
            "method": "archive_v1_genesisHash",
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
    "result": "0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800"
}
```

## Response Fields

| Field  | Type   | Description              |
| ------ | ------ | ------------------------ |
| result | string | Genesis block hash (hex) |

## Use Cases

* **Chain Identity**: Pin a client to the correct FLOP network by genesis hash
* **Fork Detection**: Reject peers reporting a different genesis
* **Archive Access**: Anchor archive queries to the genesis

## Error Handling

| Error                     | Message        | Description                                       |
| ------------------------- | -------------- | ------------------------------------------------- |
| -32603 / Internal error   | Internal error | The node failed to report the genesis hash        |
| 403 / RBAC: access denied | Access denied  | The GetBlock access token is missing or incorrect |
