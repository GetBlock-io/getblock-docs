---
description: >-
  GetBlock provides fast and reliable access to Flop nodes via JSON-RPC and
  WebSocket APIs. Connect to the Flop network without running your own
  infrastructure.
---

# Flop

FLOP is a Substrate-based Layer-1 blockchain built for the agentic economy: autonomous AI agents pay GPU miners in the native FLOP token to run inference sessions, with results verified on-chain through Proof of Inference (PoI).&#x20;

It is not an EVM chain and has no general-purpose smart-contract VM — applications interact with it through the Substrate JSON-RPC, a set of namespaced `module_method` calls (for example `chain_getBlock`, `state_getStorage`, `system_health`). The native token is FLOP (18 decimals), and accounts use the SS58 address format with prefix 42.

{% hint style="warning" %}
FLOP is currently a **public testnet** (spec ID `flop_testnet`, launched November 24, 2026). No mainnet is published yet. Treat chain state, the token, and sample values as testnet data.
{% endhint %}

## Interfaces

| Interface       | Transport                             | Use it for                                                                                  |
| --------------- | ------------------------------------- | ------------------------------------------------------------------------------------------- |
| JSON-RPC (HTTP) | Substrate JSON-RPC 2.0 over HTTP POST | Request/response queries and extrinsic submission                                           |
| Substrate       | The Substrate JSON-RPC method family  | The same namespaced `module_method` calls (served over both HTTP and WebSocket)             |
| WebSocket (WSS) | Substrate JSON-RPC 2.0 over WebSocket | The same methods, plus pub-sub subscriptions (new heads, storage changes, extrinsic status) |

The JSON-RPC and WebSocket interfaces carry the same Substrate method set; "Substrate" is that method family. HTTP is best for one-off request/response calls, while WebSocket keeps a persistent connection and is required for subscriptions. Two references follow: the [Substrate JSON-RPC API](substrate-json-rpc-api/) (request/response, HTTP + WS) and the [WebSocket Subscriptions](websocket-subscriptions-api/) (WS-only streams).

## Interface Endpoints

{% tabs %}
{% tab title="JSON-RPC (HTTP)" %}
{% code overflow="wrap" %}
```bash
https://shared.eu-central-1.getblock.io/<ACCESS-TOKEN>/
```
{% endcode %}
{% endtab %}

{% tab title="WebSocket (WSS)" %}
```bash
wss://shared.eu-central-1.getblock.io/<ACCESS-TOKEN>/
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Replace `<ACCESS-TOKEN>` with the token from the GetBlock dashboard. Each interface is provisioned as its own endpoint; the WebSocket interface is required for subscriptions.
{% endhint %}

## Network Information

<table data-search="false"><thead><tr><th>Property</th><th>Value</th></tr></thead><tbody><tr><td>Network Name</td><td>FLOP Testnet</td></tr><tr><td>Native Currency</td><td>FLOP</td></tr><tr><td>Token Decimals</td><td>18 (base unit = 10^-18 FLOP)</td></tr><tr><td>SS58 Format</td><td>42</td></tr><tr><td>Framework</td><td>Substrate (solo Layer-1)</td></tr><tr><td>Block Authoring</td><td>BABE</td></tr><tr><td>Finality</td><td>AlephBFT (deterministic)</td></tr><tr><td>Block Time</td><td>~1 second (2 MB block limit)</td></tr><tr><td>Smart Contracts</td><td>None — native runtime modules only</td></tr><tr><td>Spec ID</td><td><code>flop_testnet</code></td></tr><tr><td>Genesis Hash</td><td><code>0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800</code></td></tr></tbody></table>

{% hint style="info" %}
FLOP uses BABE for block authoring and **AlephBFT** for finality — not GRANDPA or BEEFY. The endpoint still lists `grandpa_*` and `beefy_*` methods (they are part of the stock Substrate RPC surface); on a chain finalized by AlephBFT these may return empty or inapplicable results. See [Method Availability](/broken/pages/c7ebe18438e4cf0dd56a46a376a6594e107d2f03).
{% endhint %}

## Supported Networks

| Network                  | JSON-RPC (HTTP) | WebSocket (WSS) | Frankfurt, Germany | New York, USA | Singapore, Singapore |
| ------------------------ | --------------- | --------------- | ------------------ | ------------- | -------------------- |
| Testnet (`flop_testnet`) | ✅               | ✅               | ✅                  | ❌             | ❌                    |

## APIs

* [Substrate JSON-RPC API](substrate-json-rpc-api/) — request/response methods (System, Chain, State, Childstate, Author, Payment, New JSON-RPC v1, RPC), over HTTP and WebSocket
* [WebSocket Subscriptions](websocket-subscriptions-api/)— pub-sub streams (new heads, finalized heads, storage, extrinsic status)

## Support

For technical support and questions:

* Support: [support@getblock.io](mailto:support@getblock.io)

## See Also

* [FLOP Testnet Explorer (Flopscan)](https://testnet.flopscan.io/)
* [FLOP Faucet](https://faucet.flop.network/)
* [Substrate JSON-RPC reference](https://docs.substrate.io/reference/command-line-tools/)
* [Polkadot-JS API](https://polkadot.js.org/docs/)
