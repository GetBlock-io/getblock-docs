---
description: >-
  GetBlock Solana Shreds Stream delivers raw block data straight from
  validators, over UDP, before the block is assembled.
---

# Overview

Solana Shreds Stream delivers raw block data directly from validators over UDP[^1] before the block is assembled. It gives you the earliest possible view of what is happening on Solana — earlier than any standard RPC[^2] or gRPC[^3] feed.

### What a shred is

A Solana leader does not publish a finished block all at once. As it produces a block, it splits the data into small fragments called shreds and streams them across the network through Turbine, Solana's stake-weighted propagation layer. Other validators receive the shreds and reassemble them into a complete block.

Every standard data feed sits at the end of that journey. It waits for the shreds to travel through Turbine, for the block to be reassembled, and for a commitment level to be reached before it reports anything. Shreds streaming skips the wait by reading the shreds at the source.

```mermaid
flowchart LR
    L[Leader validator] -->|shreds| T[Turbine<br/>stake-weighted hops]
    T --> RPC[Standard feed<br/>waits for reassembly<br/>+ commitment]
    L -->|direct shred stream| UDP[Your UDP listener<br/>earliest view]
```

### What you receive

From the shreds, you reconstruct transaction intent as the leader is packing it: transaction signatures, the accounts involved, the instructions (program, accounts, data), address lookup table references, and slot numbers. This arrives roughly 100 to 500 milliseconds earlier than a standard commitment-based feed reports the same activity.

That head start is the entire point. In latency-sensitive strategies, seeing a transaction before it is confirmed is the difference between reacting first and reacting too late.

### Two ways to use it

1. **As a dedicated node add-on:** You attach shreds streaming to your Solana dedicated node, giving your node and your workloads a faster, steadier source of block data.
2. **As a standalone service, no node needed:** You buy a fixed-price plan (see [pricing](solana-shreds-streaming.md#pricing)), register your server's IP and UDP port, and start receiving shreds. You do not run or rent a Solana node at all. Decoding the shreds gives you the transaction data directly.

### How the standalone service works

The service connects to validators and forwards their shreds to your listener over UDP. UDP carries data at wire speed: it has no handshakes and no retransmissions, so it removes the overhead that slows a TCP-based feed. You run a listener on an open UDP port, decode the incoming shreds into transactions, and act on them.

### Benefits

* **The earliest view of the chain:** You act on transaction intent before a standard feed reports it.
* **Lower tail latency:** Shreds arrive with less timing variance, so the feed stays steady slot after slot.
* **A redundant data path:** Direct shreds add a second source next to Turbine, which helps in remote or less-peered regions.
* **No node required:** In standalone mode, you receive data without the cost and the operations of a full Solana node.

### When to use it

* You run a high-frequency trading bot or an arbitrage engine.
* You run an MEV searcher and need to react first.
* You run a liquidation bot where a few milliseconds decide the outcome.
* You run high-frequency analytics that need the earliest possible data.

### Pricing

| Plan          | Price                     |
| ------------- | ------------------------- |
| 24-hour trial | $20                       |
| Monthly       | $300 per month            |
| Annual        | $3,000 per year (17% off) |

{% hint style="info" %}
**Year-end offer:** Monthly is $200 and Annual is $2,000 while the offer runs. The **Pricing** tab of [Shred Streams](https://account.getblock.io/products/shred-streams) in the GetBlock dashboard always shows current prices.
{% endhint %}

You can pay by card, crypto, or [GetBlock Credits](../getting-started/plans-and-limits/payment-methods.md). To get started, see the [Quickstart](quickstart.md), then the [Decoder](decoder.md).

### Decoder resources

| Resource                                                                                         | Language | What it does                                                                                               |
| ------------------------------------------------------------------------------------------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| [Quickstart](quickstart.md)                                                                      | —        | Open a UDP port, register your server in the dashboard, and confirm shreds arrive                          |
| [Decoder](decoder.md)                                                                            | Rust     | Build and run a listener that turns raw shreds into live transactions                                      |
| [getblock-shred-decoder](https://github.com/GetBlock-io/guides/tree/main/getblock-shred-decoder) | Rust     | Prints every decoded transaction live: slot, signature, and the programs it calls                          |
| [shreds-decoder-example](https://github.com/GetBlock-io/guides/tree/main/shreds-decoder-example) | Go       | Standard library only; prints per-second statistics on decoded slots, transactions, duplicates, and errors |

### Limitations

* **Pre-execution data only:** Shreds show intent, not results. You do not get success or failure, balance changes, logs, or compute usage, so some transactions you observe will later fail. Treat the stream as a signal, and confirm outcomes through a normal feed.
* **Possible packet loss:** UDP trades reliability for speed, so a raw stream may drop packets. This is acceptable for speed-critical work, but you design for it.
* **You decode the stream:** Raw shreds need a listener that decodes them. This is a low-level integration, not a single RPC call.
* **Solana-only:** Shreds is a Solana concept; the service does not apply to other chains.

### Delivery

| Field             | Value                                               |
| ----------------- | --------------------------------------------------- |
| Protocol          | UDP (raw shreds)                                    |
| Access modes      | Dedicated node add-on · standalone fixed-price plan |
| Available Regions | `eu-central-1`                                      |

[^1]: _UDP_ is a connectionless protocol, meaning that messages are sent without negotiating a connection and that _UDP_ does not keep track of what it has sent.

[^2]: **Remote Procedure Call (RPC)** is a communication protocol that lets a computer program run a function or subroutine on another computer over a network as if it were running locally

[^3]: gRPC is a high-performance, open-source universal remote procedure call (RPC) framework initially created by Google.
