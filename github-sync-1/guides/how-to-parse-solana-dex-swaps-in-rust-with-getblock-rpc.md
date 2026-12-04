---
description: >-
  Fetch Solana blocks from a GetBlock endpoint in Rust and turn them into a  
  stream of swaps on Raydium, Orca, Meteora, Pump.fun, PumpSwap and Jupiter.
hidden: true
---

# How to Parse Solana DEX Swaps in Rust with GetBlock RPC

Every Solana block holds hundreds of transactions, and a large share of them are swaps on Raydium, Orca, Meteora, Pump.fun, PumpSwap or Jupiter. A raw block does not say which ones are swaps: it gives you account keys, program IDs and balance arrays, not "this wallet sold 1 SOL for 35,000 tokens".&#x20;

The usual answer is to decode each DEX's instruction layout, which means a separate decoder per program, and the code breaks every time a program upgrades. Jupiter makes it harder still, because a single route calls several venues through inner instructions. Most projects that only need to know who traded what end up maintaining far more decoding code than they wanted.

_In this guide, you will learn how to read Solana blocks from a GetBlock Solana RPC endpoint in Rust and detect swaps on six DEXes and launchpads from balance changes, without decoding a single instruction layout._

### What you'll build

A `parse_tx(tx, fee_lamports_tolerance)` function, driven by a command-line tool that follows the chain tip, that:

1. Skips failed transactions and transactions that never touch a known DEX program, top-level or inner.
2. Computes the fee payer's net change for every token from `preTokenBalances` and `postTokenBalances`.
3. Folds the native SOL change into wrapped SOL, so buying with SOL and buying with WSOL look the same.
4. Ignores SOL changes small enough to be fees, then picks the asset that went down most and the one that went up most.
5. Returns a `Swap` with the trader, the venues touched, and the amounts sold and bought.

## Prerequisites

* **Rust stable** (installed with [rustup](https://rustup.rs/)) — this guide was tested with Rust 1.100.1.
* A [**GetBlock account**](https://account.getblock.io/) — free to create.
* A [**Solana Mainnet endpoint**](https://account.getblock.io/) — created in the GetBlock dashboard. Any plan works, because the guide uses plain JSON-RPC.
* Basic Rust knowledge (structs, `async`/`await`, `Option` and `Result`).

## Project Setup

{% stepper %}
{% step %}
### Create the project and add dependencies

```bash
cargo new solana-swap-parser
cd solana-swap-parser
mkdir -p tests/fixtures
```

Replace `Cargo.toml` with the following. The package is named `getblock-swap-parser`, so its library is imported as `getblock_swap_parser`.

{% code title="Cargo.toml" overflow="wrap" %}
```toml
[package]
name = "getblock-swap-parser"
version = "0.1.0"
edition = "2021"
description = "Parse DEX and launchpad swaps from Solana blocks fetched through a GetBlock RPC endpoint"

[dependencies]
anyhow = "1"
clap = { version = "4", features = ["derive"] }
reqwest = { version = "0.12", default-features = false, features = ["json", "rustls-tls"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["macros", "rt-multi-thread", "time"] }
```
{% endcode %}

`reqwest` is built with `rustls-tls` instead of the default OpenSSL backend, so the project compiles without system TLS libraries.
{% endstep %}

{% step %}
### Get your Solana endpoint

In your [GetBlock dashboard](https://account.getblock.io/), create a **Solana** endpoint on **Mainnet** and copy its JSON-RPC URL. It looks like this, with the region you chose:

```bash
https://shared.eu-central-1.getblock.io/<ACCESS_TOKEN>/
```

Export it so the program can read it:

```bash
export GETBLOCK_URL="https://shared.eu-central-1.getblock.io/<ACCESS_TOKEN>/"
```

The program reads the endpoint only from `GETBLOCK_URL` and has no `--url` flag. A flag would leave the access token in your shell history and in the process list, where other users on the machine can see it.

{% hint style="warning" %}
The access token is part of the URL, so treat the whole URL as a secret. Do not commit it or paste it into logs.
{% endhint %}
{% endstep %}

{% step %}
### Make a raw request

Before writing any Rust, check what the node returns. First ask for the latest confirmed slot:

```bash
curl -s "$GETBLOCK_URL" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"getSlot","params":[{"commitment":"confirmed"}]}'
```

```json
{"jsonrpc":"2.0","result":477432666,"id":1}
```

Then fetch that block with the exact settings the program uses:

```bash
curl -s "$GETBLOCK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlock",
    "params": [477432666, {
      "encoding": "jsonParsed",
      "transactionDetails": "full",
      "rewards": false,
      "maxSupportedTransactionVersion": 1,
      "commitment": "confirmed"
    }]
  }'
```

| Parameter                        | Type     | Description                                                                                                                                                                               |
| -------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `slot`                           | `u64`    | The slot to fetch. The first element of `params`.                                                                                                                                         |
| `encoding`                       | `string` | `jsonParsed` returns account keys as objects with a `signer` flag, and token balances with owner and mint.                                                                                |
| `transactionDetails`             | `string` | `full` includes each transaction's message and `meta`, which holds the balance arrays this guide relies on.                                                                               |
| `rewards`                        | `bool`   | `false` drops the block rewards list, which the parser does not need.                                                                                                                     |
| `maxSupportedTransactionVersion` | `number` | The highest transaction version your client can read. Set it to `1`: mainnet blocks contain v1 transactions, and with a lower value the node rejects the whole block with error `-32015`. |
| `commitment`                     | `string` | `confirmed` reads a block as soon as a supermajority has voted on it, without waiting for finalization.                                                                                   |

Each transaction in the response has the two parts the parser uses: `transaction.message` (the signers and the programs called) and `meta` (balances before and after).
{% endstep %}

{% step %}
### Define the block types

Create `src/block.rs`. These structs map only the fields the parser reads, and `serde` ignores the rest of the response.

{% code title="src/block.rs" overflow="wrap" %}
```rust
//! Minimal serde types for a `getBlock` response (jsonParsed encoding, legacy, v0 and v1 transactions).

use serde::Deserialize;

#[derive(Debug, Deserialize)]
pub struct Block {
    pub blockhash: String,
    #[serde(rename = "parentSlot")]
    pub parent_slot: u64,
    #[serde(rename = "blockTime")]
    pub block_time: Option<i64>,
    #[serde(default)]
    pub transactions: Vec<Tx>,
}

#[derive(Debug, Deserialize)]
pub struct Tx {
    pub transaction: Inner,
    pub meta: Option<Meta>,
}

#[derive(Debug, Deserialize)]
pub struct Inner {
    pub signatures: Vec<String>,
    pub message: Message,
}

#[derive(Debug, Deserialize)]
pub struct Message {
    #[serde(rename = "accountKeys")]
    pub account_keys: Vec<AccountKey>,
    #[serde(default)]
    pub instructions: Vec<Ix>,
}

#[derive(Debug, Deserialize)]
pub struct AccountKey {
    pub pubkey: String,
    #[serde(default)]
    pub signer: bool,
}

#[derive(Debug, Deserialize)]
pub struct Ix {
    #[serde(rename = "programId")]
    pub program_id: String,
}

#[derive(Debug, Deserialize)]
pub struct Meta {
    pub err: Option<serde_json::Value>,
    #[serde(rename = "preTokenBalances", default)]
    pub pre_token_balances: Vec<TokenBalance>,
    #[serde(rename = "postTokenBalances", default)]
    pub post_token_balances: Vec<TokenBalance>,
    #[serde(rename = "preBalances", default)]
    pub pre_balances: Vec<u64>,
    #[serde(rename = "postBalances", default)]
    pub post_balances: Vec<u64>,
    #[serde(rename = "innerInstructions", default)]
    pub inner_instructions: Vec<InnerIxs>,
}

#[derive(Debug, Deserialize)]
pub struct InnerIxs {
    pub instructions: Vec<Ix>,
}

#[derive(Debug, Deserialize)]
pub struct TokenBalance {
    pub mint: String,
    pub owner: Option<String>,
    #[serde(rename = "uiTokenAmount")]
    pub ui_token_amount: UiAmount,
}

#[derive(Debug, Deserialize)]
pub struct UiAmount {
    /// Raw integer amount as a string (can exceed i64 for some tokens, so we parse as i128).
    pub amount: String,
    pub decimals: u8,
}
```
{% endcode %}

Token amounts arrive as strings because they can exceed what JSON numbers hold safely. The parser converts them to `i128`, so a balance change can be negative.
{% endstep %}

{% step %}
### List the programs to watch

Create `src/programs.rs` with the program IDs of the venues you want to recognise:

{% code title="src/programs.rs" overflow="wrap" %}
```rust
//! Program IDs of the DEXes and launchpads this guide recognises.

pub const PROGRAMS: &[(&str, &str)] = &[
    ("675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8", "Raydium AMM v4"),
    ("CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C", "Raydium CPMM"),
    ("whirLbMiicVdio4qvUfM5KAg6Ct8VwpYzGff3uctyCc", "Orca Whirlpool"),
    ("LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo", "Meteora DLMM"),
    ("6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P", "Pump.fun"),
    ("pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA", "PumpSwap"),
    ("JUP6LkbZbjS1jKKwapdHNy74zcZ3tLUZoi5QNyVTaV4", "Jupiter v6"),
];

pub fn label(program_id: &str) -> Option<&'static str> {
    PROGRAMS.iter().find(|(id, _)| *id == program_id).map(|(_, n)| *n)
}
```
{% endcode %}

To add a venue, add its program ID and a label. Check each ID against the project's own documentation before you rely on it.
{% endstep %}

{% step %}
### Write the RPC client

Create `src/rpc.rs`. It wraps two methods, `getSlot` and `getBlock`, around a single JSON-RPC `call` helper:

{% code title="src/rpc.rs" overflow="wrap" %}
```rust
//! getBlock over a GetBlock JSON-RPC endpoint.

use crate::block::Block;
use anyhow::{anyhow, bail, Context, Result};
use serde_json::json;
use std::time::Duration;

pub struct Rpc {
    url: String,
    http: reqwest::Client,
}

impl Rpc {
    /// `url` looks like `https://shared.eu-central-1.getblock.io/<ACCESS_TOKEN>/`
    pub fn new(url: impl Into<String>) -> Result<Self> {
        let url = url.into();
        // The access token travels in the URL, so never send it unencrypted.
        if !url.starts_with("https://") {
            bail!("the endpoint URL must start with https://");
        }
        // Without timeouts, a node that stops answering would hang the program
        // forever. A full block can take several seconds, so allow 60 s per call.
        let http = reqwest::Client::builder()
            .connect_timeout(Duration::from_secs(10))
            .timeout(Duration::from_secs(60))
            .build()
            .context("building HTTP client")?;
        Ok(Self { url, http })
    }

    async fn call(&self, method: &str, params: serde_json::Value) -> Result<serde_json::Value> {
        let body = json!({"jsonrpc": "2.0", "id": 1, "method": method, "params": params});
        // The access token is part of the URL, so strip the URL from every
        // reqwest error before it can reach a log or terminal.
        let v: serde_json::Value = self
            .http
            .post(&self.url)
            .json(&body)
            .send()
            .await
            .map_err(|e| e.without_url())
            .context("sending request")?
            .error_for_status()
            .map_err(|e| e.without_url())?
            .json()
            .await
            .map_err(|e| e.without_url())
            .context("decoding response")?;
        if let Some(e) = v.get("error") {
            return Err(anyhow!("rpc error: {e}"));
        }
        v.get("result")
            .cloned()
            .ok_or_else(|| anyhow!("no result field"))
    }

    pub async fn get_slot(&self) -> Result<u64> {
        let r = self
            .call("getSlot", json!([{"commitment": "confirmed"}]))
            .await?;
        r.as_u64().ok_or_else(|| anyhow!("bad slot"))
    }

    /// Returns None for skipped slots (the node has no block for them).
    pub async fn get_block(&self, slot: u64) -> Result<Option<Block>> {
        let params = json!([slot, {
            "encoding": "jsonParsed",
            "transactionDetails": "full",
            "rewards": false,
            "maxSupportedTransactionVersion": 1,
            "commitment": "confirmed"
        }]);
        match self.call("getBlock", params).await {
            Ok(v) => Ok(Some(serde_json::from_value(v)?)),
            Err(e) if e.to_string().contains("-32007") || e.to_string().contains("-32009") => {
                Ok(None)
            }
            Err(e) => Err(e),
        }
    }
}
```
{% endcode %}

Skipped slots are normal on Solana: a leader can miss its slot, and no block is produced. The node answers those with error `-32007` or `-32009`, and `get_block` turns them into `None` so the caller can move on.

Three safeguards protect the access token in the URL and keep the program from stalling:

* `new` refuses any URL that does not start with `https://`, so the token is never sent unencrypted.
* The client has a 10-second connect timeout and a 60-second limit per call. Without them, a node that stops answering would hang the program forever.
* `call` strips the URL from every HTTP error with `without_url()`. By default `reqwest` includes the request URL in its error message, and with GetBlock that URL contains your access token.
{% endstep %}

{% step %}
### Detect swaps from balance changes

Create `src/swap.rs`. This is the core of the guide:

{% code title="src/swap.rs" overflow="wrap" %}
```rust
//! Swap detection from balance changes.
//!
//! Idea: instead of decoding every DEX's instruction layout, look at what the
//! transaction did to the fee payer's balances. A swap is "one asset went down,
//! another went up". The programs invoked tell us which venue it was.

use crate::block::{Block, Tx};
use crate::programs;
use std::collections::BTreeMap;

pub const WSOL: &str = "So11111111111111111111111111111111111111112";

#[derive(Debug, Clone, PartialEq)]
pub struct Swap {
    pub signature: String,
    pub trader: String,
    pub venues: Vec<&'static str>,
    pub sold_mint: String,
    pub sold_raw: u128,
    pub sold_decimals: u8,
    pub bought_mint: String,
    pub bought_raw: u128,
    pub bought_decimals: u8,
}

impl Swap {
    pub fn sold_ui(&self) -> f64 { self.sold_raw as f64 / 10f64.powi(self.sold_decimals as i32) }
    pub fn bought_ui(&self) -> f64 { self.bought_raw as f64 / 10f64.powi(self.bought_decimals as i32) }
}

/// Every program touched by the transaction, top level and inner (CPI) instructions.
fn programs_invoked(tx: &Tx) -> Vec<&str> {
    let mut v: Vec<&str> = tx.transaction.message.instructions.iter().map(|i| i.program_id.as_str()).collect();
    if let Some(m) = &tx.meta {
        for g in &m.inner_instructions {
            v.extend(g.instructions.iter().map(|i| i.program_id.as_str()));
        }
    }
    v
}

/// Net change per mint for one owner. Native SOL is folded into the WSOL mint so
/// "buy with SOL" and "buy with wrapped SOL" look the same.
fn deltas(tx: &Tx, owner: &str, owner_index: usize) -> BTreeMap<String, (i128, u8)> {
    let mut d: BTreeMap<String, (i128, u8)> = BTreeMap::new();
    let Some(m) = &tx.meta else { return d };
    for b in &m.pre_token_balances {
        if b.owner.as_deref() == Some(owner) {
            let e = d.entry(b.mint.clone()).or_insert((0, b.ui_token_amount.decimals));
            e.0 -= b.ui_token_amount.amount.parse::<i128>().unwrap_or(0);
        }
    }
    for b in &m.post_token_balances {
        if b.owner.as_deref() == Some(owner) {
            let e = d.entry(b.mint.clone()).or_insert((0, b.ui_token_amount.decimals));
            e.0 += b.ui_token_amount.amount.parse::<i128>().unwrap_or(0);
        }
    }
    if let (Some(pre), Some(post)) = (m.pre_balances.get(owner_index), m.post_balances.get(owner_index)) {
        // This change includes the transaction fee. parse_tx ignores SOL changes
        // below its dust tolerance, so a plain fee payment is not read as a sale.
        let sol = *post as i128 - *pre as i128;
        let e = d.entry(WSOL.to_string()).or_insert((0, 9));
        e.0 += sol;
    }
    d
}

/// Parse one transaction. Returns None if it is not a recognisable swap.
pub fn parse_tx(tx: &Tx, fee_lamports_tolerance: i128) -> Option<Swap> {
    let meta = tx.meta.as_ref()?;
    if meta.err.is_some() {
        return None; // failed transactions did not move anything
    }
    let mut venues: Vec<&'static str> = programs_invoked(tx).into_iter().filter_map(programs::label).collect();
    venues.sort();
    venues.dedup();
    if venues.is_empty() {
        return None;
    }
    let (idx, payer) = tx.transaction.message.account_keys.iter().enumerate().find(|(_, k)| k.signer)?;
    let d = deltas(tx, &payer.pubkey, idx);

    // Ignore dust (the transaction fee on the SOL leg).
    let mut sold: Option<(&String, i128, u8)> = None;
    let mut bought: Option<(&String, i128, u8)> = None;
    for (mint, (delta, dec)) in &d {
        let dust = if mint == WSOL { fee_lamports_tolerance } else { 0 };
        if *delta < -dust {
            if sold.map_or(true, |s| delta.abs() > s.1.abs()) { sold = Some((mint, *delta, *dec)); }
        } else if *delta > dust {
            if bought.map_or(true, |b| *delta > b.1) { bought = Some((mint, *delta, *dec)); }
        }
    }
    let (s, b) = (sold?, bought?);
    Some(Swap {
        signature: tx.transaction.signatures.first()?.clone(),
        trader: payer.pubkey.clone(),
        venues,
        sold_mint: s.0.clone(),
        sold_raw: s.1.unsigned_abs(),
        sold_decimals: s.2,
        bought_mint: b.0.clone(),
        bought_raw: b.1 as u128,
        bought_decimals: b.2,
    })
}

pub fn parse_block(block: &Block) -> Vec<Swap> {
    block.transactions.iter().filter_map(|t| parse_tx(t, 100_000)).collect()
}
```
{% endcode %}

Here is how `parse_tx` decides:

1. **Venue check.** `programs_invoked` collects program IDs from both top-level and inner (CPI) instructions. A swap routed through Jupiter therefore lists every venue it touched, for example `Jupiter v6+Orca Whirlpool+PumpSwap`.
2. **Trader.** The first signer is the fee payer, and the swap is attributed to that wallet.
3. **Net change.** `deltas` subtracts the payer's `preTokenBalances` from its `postTokenBalances` for each mint, then adds the native SOL change to the WSOL entry.
4. **Dust filter.** A SOL change of 100,000 lamports or less is ignored, so the transaction fee alone never looks like a sale.
5. **Result.** The largest decrease is what was sold and the largest increase is what was bought. If either side is missing, it is not a swap.
{% endstep %}

{% step %}
### Wire up the entry point

Create `src/lib.rs` to expose the modules, so the tests can use them too:

{% code title="src/lib.rs" %}
```rust
pub mod block;
pub mod programs;
pub mod rpc;
pub mod swap;
```
{% endcode %}

Then replace `src/main.rs`. It reads the endpoint from `GETBLOCK_URL`, and `short` trims addresses for display without panicking on an unexpected string. With `--slot` it parses one block and exits. Without it, it follows the tip: it polls `getSlot`, reads every new slot in order, and retries a slot up to five times, because a slot can be reported before its block is readable.

{% code title="src/main.rs" overflow="wrap" %}
```rust
use anyhow::{Context, Result};
use clap::Parser;
use getblock_swap_parser::{rpc::Rpc, swap};
use std::time::Duration;

/// The endpoint is read only from the GETBLOCK_URL environment variable, never
/// from a flag: a flag would leave the access token in shell history and in the
/// process list.
#[derive(Parser)]
#[command(about = "Stream parsed DEX and launchpad swaps from a GetBlock Solana endpoint.\nSet GETBLOCK_URL to your endpoint, e.g. https://shared.eu-central-1.getblock.io/<ACCESS_TOKEN>/")]
struct Args {
    /// Parse a single slot and exit. Without this, follow the chain tip.
    #[arg(long)]
    slot: Option<u64>,
    /// Only show swaps on this venue, e.g. "Pump.fun"
    #[arg(long)]
    venue: Option<String>,
}

/// The first `n` characters of `s`, or all of `s` if it is shorter. Unlike
/// `&s[..n]`, this never panics on a short or unexpected string from the node.
fn short(s: &str, n: usize) -> &str {
    s.get(..n).unwrap_or(s)
}

fn print(slot: u64, s: &swap::Swap) {
    println!(
        "slot {slot} {} {} sold {:.6} {} for {:.6} {} ({})",
        s.venues.join("+"),
        short(&s.trader, 8),
        s.sold_ui(),
        short(&s.sold_mint, 6),
        s.bought_ui(),
        short(&s.bought_mint, 6),
        &s.signature
    );
}

#[tokio::main]
async fn main() -> Result<()> {
    let a = Args::parse();
    let url = std::env::var("GETBLOCK_URL")
        .context("set GETBLOCK_URL to your GetBlock Solana endpoint")?;
    let rpc = Rpc::new(url)?;
    let show = |slot: u64, swaps: Vec<swap::Swap>| {
        for s in swaps.iter().filter(|s| {
            a.venue
                .as_ref()
                .map_or(true, |v| s.venues.contains(&v.as_str()))
        }) {
            print(slot, s);
        }
    };
    if let Some(slot) = a.slot {
        match rpc.get_block(slot).await? {
            Some(b) => show(slot, swap::parse_block(&b)),
            None => println!("slot {slot} was skipped or is not available"),
        }
        return Ok(());
    }
    let mut next = rpc.get_slot().await?;
    loop {
        let tip = rpc.get_slot().await?;
        while next <= tip {
            // A slot can be reported before its block is readable; retry a few times.
            let mut block = None;
            for _ in 0..5 {
                block = rpc.get_block(next).await?;
                if block.is_some() {
                    break;
                }
                tokio::time::sleep(Duration::from_millis(300)).await;
            }
            if let Some(b) = block {
                show(next, swap::parse_block(&b));
            }
            next += 1;
        }
        tokio::time::sleep(Duration::from_millis(400)).await;
    }
}
```
{% endcode %}
{% endstep %}

{% step %}
### Test against a fixture block

Create `tests/fixtures/pumpfun_buy.json`. It is a hand-built block with three transactions: a Pump.fun buy, a failed transaction, and a plain SOL transfer.

{% code title="tests/fixtures/pumpfun_buy.json" overflow="wrap" %}
```json
{
  "blockhash": "11111111111111111111111111111111",
  "parentSlot": 99,
  "blockTime": 1760000000,
  "transactions": [
    {
      "transaction": {
        "signatures": ["5swapSigAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"],
        "message": {
          "accountKeys": [
            {"pubkey": "TraderWa11etAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", "signer": true},
            {"pubkey": "6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P", "signer": false}
          ],
          "instructions": [
            {"programId": "ComputeBudget111111111111111111111111111111"},
            {"programId": "6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P"}
          ]
        }
      },
      "meta": {
        "err": null,
        "preBalances": [5000000000, 0],
        "postBalances": [3999000000, 0],
        "preTokenBalances": [],
        "postTokenBalances": [
          {"mint": "MintTokenXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX", "owner": "TraderWa11etAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
           "uiTokenAmount": {"amount": "35000000000", "decimals": 6}}
        ],
        "innerInstructions": [
          {"instructions": [{"programId": "TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA"}]}
        ]
      }
    },
    {
      "transaction": {
        "signatures": ["5failedSigBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB"],
        "message": {
          "accountKeys": [{"pubkey": "TraderWa11etAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", "signer": true}],
          "instructions": [{"programId": "6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P"}]
        }
      },
      "meta": {"err": {"InstructionError": [1, "Custom"]}, "preBalances": [5000000000], "postBalances": [4999995000]}
    },
    {
      "transaction": {
        "signatures": ["5transferSigCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC"],
        "message": {
          "accountKeys": [{"pubkey": "TraderWa11etAAAAAAAAAAAAAAAAAAAAAAAAAAAAA", "signer": true}],
          "instructions": [{"programId": "11111111111111111111111111111111"}]
        }
      },
      "meta": {"err": null, "preBalances": [5000000000], "postBalances": [4000000000]}
    }
  ]
}
```
{% endcode %}

Create `tests/parse.rs`. It checks that only the buy is reported, and with the right amounts:

{% code title="tests/parse.rs" overflow="wrap" %}
```rust
use getblock_swap_parser::{block::Block, swap};

fn load() -> Block {
    serde_json::from_str(include_str!("fixtures/pumpfun_buy.json")).unwrap()
}

#[test]
fn finds_the_pumpfun_buy() {
    let swaps = swap::parse_block(&load());
    assert_eq!(swaps.len(), 1, "failed tx and plain transfer must be ignored");
    let s = &swaps[0];
    assert_eq!(s.venues, vec!["Pump.fun"]);
    assert_eq!(s.sold_mint, swap::WSOL);
    assert_eq!(s.sold_raw, 1_001_000_000); // 1.001 SOL leaves the wallet
    assert_eq!(s.bought_raw, 35_000_000_000);
    assert!((s.bought_ui() - 35_000.0).abs() < 1e-9);
}

#[test]
fn transfer_without_a_dex_is_not_a_swap() {
    let b = load();
    assert!(swap::parse_tx(&b.transactions[2], 100_000).is_none());
}
```
{% endcode %}

Run the tests. They need no network access:

```bash
cargo test
```

```
running 2 tests
test finds_the_pumpfun_buy ... ok
test transfer_without_a_dex_is_not_a_swap ... ok
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

The buy reports 1.001 SOL sold rather than 1 SOL, because the payer's SOL change includes the transaction fee.
{% endstep %}

{% step %}
### Run it

Parse a single slot:

```bash
cargo run --release -- --slot 477432666
```

Follow the chain tip (press `Ctrl+C` to stop):

```bash
cargo run --release
```

Show only one venue. The name must match a label in `src/programs.rs` exactly, and routed swaps that passed through that venue are included:

```bash
cargo run --release -- --venue Pump.fun
```

**Expected output**

Each line shows the slot, the venues, the first 8 characters of the trader's address, the amounts with the first 6 characters of each mint, and the transaction signature:

```
slot 477432666 PumpSwap 2xpwn1DK sold 0.053351 So1111 for 40479.302395 2qvMaV (2YwZUG3xTdWLTf6j1iN2z89YXgf3y66bnSRoRa3TdkU6RWMuESF5v3yGSR4teJY6vU6arjW9uuo67kXexhLpvFVb)
slot 477432666 PumpSwap CBKNgGrL sold 1.425669 So1111 for 581398.412125 26DKbU (58Fe68D629ZZJqDDdsG1KosEW8KgLXNmnvGFodU2dZZ2LxVG7BNDWXmcUQrzfxgs4XHN18xGpweUN2RededLv895)
slot 477432666 PumpSwap 2EdQSkmH sold 0.783668 So1111 for 57235.090397 CeoEJB (WW1Zqjt7QoLaNV84PUdaV4R8pDURVQpnNjZni9QfPKZkGk89cNfPg2ZeqK6LRF82rxV5tiNDQXc4PkEKaS18ntu)
slot 477432666 Pump.fun+PumpSwap 2tpXLz3Q sold 99348.562644 7G5mby for 0.042384 So1111 (4foQhyRKysnLSHtyrJeUyUeYjQ4jSz2yTiM7NF7fwZwJHeH2bas9as4kSTFw9QpfjsSK5USyfec8SZD4qX2MwbLb)
slot 477432666 Jupiter v6+Orca Whirlpool+PumpSwap 3rZdG9N1 sold 0.155000 So1111 for 199097.945118 J4dQnM (4AnkgYwErUowr5kk5t8zB6LPCxGmSjxdNcd65qurL7KgxWCZ6cVcwHgg6fodN2RsUDE96YJEBmdmEhGDxVWevXaS)
slot 477432666 PumpSwap GMAXJmMi sold 0.001552 So1111 for 148.874890 3g1eBH (pBPFB1cHWFJibLdWpriKftTotYAbRLVXSx8K3wf1dUQ9tWNrXwuy5Z42fncXyhpfvh7icpe94GP5bJyYv5KEAiK)
...
```

`So1111` is wrapped SOL, which includes native SOL.

{% hint style="info" %}
A full Solana block is several megabytes of JSON, and `getBlock` can take seconds to return it. This program fetches one block at a time, so when following the tip it gradually falls behind the chain while still printing every swap in order. Use it to learn the method or to backfill recent slots. For live trading signals, fetch several slots concurrently or move to a stream such as GetBlock's [Yellowstone gRPC](../add-ons/yellowstone-grpc-api/).
{% endhint %}
{% endstep %}
{% endstepper %}

## Troubleshooting

<table data-search="false"><thead><tr><th>Symptom</th><th>Likely cause</th><th>Fix</th></tr></thead><tbody><tr><td><code>rpc error: {"code":-32015,"message":"Transaction version (1) is not supported..."}</code></td><td><code>maxSupportedTransactionVersion</code> is <code>0</code> or missing</td><td>Set it to <code>1</code> in <code>src/rpc.rs</code>. Mainnet blocks contain v1 transactions.</td></tr><tr><td><code>Error: set GETBLOCK_URL to your GetBlock Solana endpoint</code></td><td><code>GETBLOCK_URL</code> is not set in this shell</td><td>Run <code>export GETBLOCK_URL=...</code> again in the same terminal.</td></tr><tr><td><code>Error: the endpoint URL must start with https://</code></td><td>The URL was copied without its scheme, or with <code>http://</code></td><td>Use the full <code>https://</code> URL from the dashboard.</td></tr><tr><td><code>operation timed out</code></td><td>The node did not answer within the connect or request timeout</td><td>Check your network and the endpoint's region, then retry.</td></tr><tr><td><code>HTTP status client error (401 Unauthorized)</code></td><td>The access token is wrong or was deleted, or the host is for a different region than the token</td><td>Copy the full endpoint URL again from the GetBlock dashboard, host included. The node's response body reads <code>Unknown token</code>.</td></tr><tr><td><code>HTTP status client error (429 Too Many Requests)</code></td><td>Following the tip sends a <code>getBlock</code> for every slot and exceeds your plan's request rate</td><td>Use <code>--slot</code> for one-off checks, or move to a plan with a higher rate limit.</td></tr><tr><td><code>slot N was skipped or is not available</code></td><td>No block was produced in that slot</td><td>Nothing to fix: skipped slots are normal on Solana. Try the next slot.</td></tr><tr><td><code>rpc error: {"code":-32001,"message":"Block N cleaned up, does not exist on node. First available block: ..."}</code></td><td>The slot is older than the history the node keeps</td><td>Pass a slot at or after the <code>First available block</code> in the message.</td></tr><tr><td>A slot prints nothing</td><td>The block had no swaps on the listed venues, or <code>--venue</code> does not match a label</td><td>Check the spelling and case against <code>src/programs.rs</code>, for example <code>Pump.fun</code>.</td></tr><tr><td>The printed slot numbers fall further behind the tip</td><td>Blocks are fetched one at a time, and a full block can take several seconds to download, while Solana produces a new slot about every 400 ms</td><td>Run it close to your endpoint's region, fetch several slots concurrently, or switch to a gRPC stream for live data.</td></tr><tr><td>A trade you expected is missing</td><td>The trader used a separate signer wallet, or the swap was paid for by a relayer</td><td>The parser credits the fee payer only. See the limits in the project README.</td></tr></tbody></table>

## Conclusion

You built a Rust tool that reads Solana blocks from a GetBlock endpoint and reports swaps on Raydium, Orca, Meteora, Pump.fun, PumpSwap and Jupiter. It combines `getBlock` with `jsonParsed` encoding and `maxSupportedTransactionVersion: 1`, program matching across top-level and inner instructions, and the fee payer's net balance change, so it needs no per-DEX instruction decoding.

### Resources

* [Solana API reference](../api-reference/solana-sol/)
* [getBlock method](../api-reference/solana-sol/getblock-solana.md)
* [getSlot method](../api-reference/solana-sol/getslot-solana.md)
* [Create a Solana endpoint](https://account.getblock.io/)
* [GitHub project repo](https://github.com/GetBlock-io/guides/tree/main/solana-swap-parser)
