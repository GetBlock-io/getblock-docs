---
description: >-
  Example code for the system_properties JSON-RPC method. Complete guide on how
  to use system_properties JSON-RPC in GetBlock Web3 documentation.
---

# system\_properties - Flop

Returns the chain-specific properties defined in the chain spec: the SS58 address format, token decimals, and token symbol. Essential for formatting balances and addresses correctly.

{% hint style="info" %}
Available over both the JSON-RPC (HTTP) and WebSocket interfaces.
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
    "method": "system_properties",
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
    method: 'system_properties',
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
        'method': 'system_properties',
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
            "method": "system_properties",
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
    "result": {
        "ss58Format": 42,
        "tokenDecimals": [
            18
        ],
        "tokenSymbol": [
            "FLOP"
        ]
    }
}
```

## Response Fields

| Field         | Type    | Description                                |
| ------------- | ------- | ------------------------------------------ |
| ss58Format    | integer | SS58 address prefix (42 for FLOP)          |
| tokenDecimals | array   | Decimals of the native token (18 for FLOP) |
| tokenSymbol   | array   | Native token symbol (FLOP)                 |

## Use Cases

* **Balance Formatting**: Read tokenDecimals to convert the base unit (10^-18) to FLOP
* **Address Encoding**: Use ss58Format to encode/validate addresses
* **UI Setup**: Label amounts with the token symbol

## Error Handling

| Error                     | Message        | Description                                       |
| ------------------------- | -------------- | ------------------------------------------------- |
| -32603 / Internal error   | Internal error | The node failed to return properties              |
| 403 / RBAC: access denied | Access denied  | The GetBlock access token is missing or incorrect |
