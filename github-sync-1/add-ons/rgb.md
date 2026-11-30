---
description: >-
  GetBlock RGB issue and transfer tokens, stablecoins, and other digital assets
  on Bitcoin and Lightning, with contract data kept off-chain and secured by
  Bitcoin's own double-spend protection.
---

# RGB

The RGB add-on brings the RGB protocol to your dedicated Bitcoin node. RGB lets you issue and transfer tokens, stablecoins, collectibles, and other digital assets on Bitcoin and the Lightning Network, without a sidechain, a bridge, or any change to Bitcoin's consensus rules.

{% hint style="warning" %}
**Available on Dedicated Bitcoin nodes only.**
{% endhint %}

Bitcoin has no notion of a token. Bitcoin Script cannot hold a balance or a contract state, so a Bitcoin node cannot issue an asset, track who owns it, or check that a transfer follows its rules. Earlier protocols worked around this by writing asset data into Bitcoin transactions, as Omni and BRC-20 do: every balance becomes public, and asset activity competes with ordinary payments for block space.

RGB takes the opposite route. Contract state stays off-chain with the parties who hold it, and each receiver checks only the history of the assets it receives, a model called client-side validation[^1]. Every piece of state is bound to a Bitcoin UTXO through a single-use seal[^2]. A transfer spends that UTXO, and the Bitcoin transaction carries only a small commitment to the new state. Because Bitcoin lets each UTXO be spent once, an RGB asset cannot be spent twice.

```mermaid
flowchart LR
    S["Sender wallet<br/>new state transition"] -->|"consignment<br/>off-chain"| R["Receiver wallet<br/>validates the history"]
    S -->|"commitment in a<br/>Bitcoin transaction"| N[Dedicated Bitcoin node]
    N -->|"seal closed:<br/>UTXO spent once"| R
```

The chain never sees the asset, the amount, or the parties. An observer sees an ordinary Bitcoin transaction, and only the sender and receiver see what moved. The node handles the Bitcoin side of every transfer: it reads the chain, confirms that the UTXOs holding RGB state are spent only once, and broadcasts the transactions that close seals. Whether a transfer is valid is determined by the receiving wallet based on the consignment[^3] it receives. That history cannot be rebuilt from the chain, so wallets must store and back up consignments alongside their keys.

### What you can do

* **Issue assets:** Create fungible tokens, stablecoins, and unique assets as RGB contracts. Each contract follows a schema that defines its state and the rules a transfer must obey.
* **Transfer assets privately:** Send an asset by passing its history directly to the receiver, who validates it before accepting.
* **Move assets over Lightning:** Route RGB assets through RGB-enabled Lightning channels, at Lightning speed and cost.
* **Batch transfers:** Commit many state transitions in a single Bitcoin transaction, so asset volume does not compete for block space.
* **Anchor proofs:** Timestamp a document or agreement against Bitcoin without publishing its content.

### Benefits

* **Bitcoin security, no new trust:** Assets are protected by Bitcoin's proof-of-work. There is no validator set, federation, custodian, or bridge.
* **Private by default:** Balances, amounts, and ownership never appear on-chain.
* **Light on block space:** Off-chain state and batched commitments keep asset activity out of the fee market.
* **Beyond simple tokens:** Schemas support contracts with custom state and validation rules.

### When to use it

* You build a wallet or exchange that holds stablecoins on Bitcoin. Tether has announced plans to issue USDT on RGB.
* You issue a token, a collectible, or a tokenized real-world asset and want it to settle on Bitcoin.
* You build Lightning payment flows that carry assets other than BTC.
* You need private, Bitcoin-anchored proof that a document existed at a given time.

[^1]: **Client-side validation** means each participant checks only the part of a contract's history that concerns their own assets, instead of every node checking every contract.

[^2]: A **single-use seal** is a commitment that can be closed only once. RGB uses a Bitcoin UTXO as the seal: spending the UTXO closes it and makes the state change final.

[^3]: A **consignment** is the package of contract data a sender passes to a receiver: the asset's genesis, the state transitions that lead to the transfer, and the Bitcoin anchors that prove them.
