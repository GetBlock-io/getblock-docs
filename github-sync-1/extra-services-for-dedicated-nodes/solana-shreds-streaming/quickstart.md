---
description: >-
  Receive GetBlock Solana Shreds Streaming on your own server and decode raw
  shreds into live transactions with a Rust listener.
---

# Quickstart

This guide takes you from an empty server to live Solana transactions decoded from GetBlock Shreds Streaming. At the end, a Rust listener prints every non-vote transaction as the leader packs it:

{% code overflow="wrap" %}
```bash
slot 482566853  41vKcGtBBTBeDWGTrwvyjDTBRnqPFzSB2s5YEEvDDy9haQ6se3DVdnW4YerGZwiGWbtwSb5winGnpGfde4rhWQqB  programs: ComputeBudge…, dammHkt7jmyt…
```
{% endcode %}

```mermaid
flowchart LR
    L[Solana leader] -->|shreds| G[GetBlock<br/>eu-central-1]
    G -->|UDP push| S[Your server<br/>UDP port]
    S --> D[Rust decoder]
    D --> T[Transactions<br/>slot, signature, programs]
```

### Prerequisites

* An active Solana Shred Streaming plan or trial in the [GetBlock dashboard](https://account.getblock.io/products/shred-streams).
* A Linux server with a public IPv4 address and root or `sudo` access. The service streams from `eu-central-1` (Frankfurt), so a server in or near Frankfurt keeps the extra network hop short.
* Roughly 40 Mbit/s of inbound bandwidth to spare. A typical mainnet stream runs at about 3,500 shreds per second, at about 1.2 KB each.

{% hint style="info" %}
GetBlock **pushes** shreds to the address you register. Nothing connects from your side, so every command in this guide runs on the server you register as the destination, not on your local machine.
{% endhint %}

## Set up the stream

{% stepper %}
{% step %}
### Open a UDP port on your server

Pick a port for the stream. This guide uses `8001`. A port above 1024 avoids clashing with web servers and does not need root to bind.

```bash
sudo ufw allow 8001/udp
```

If your hosting provider has its own firewall (Hetzner Cloud Firewall, AWS security groups, GCP firewall rules), add an inbound **UDP** rule for the same port there too. Many default rules allow TCP only.
{% endstep %}

{% step %}
### Register your server in the dashboard

1. Open **Products → Shred Streams** in the [GetBlock dashboard](https://account.getblock.io/products/shred-streams) and go to the **Connection** tab.
2. Under **UDP**, enter your server's public IP and the port from step 1. The region is **Germany, Frankfurt**.
3. Click **Save changes**.

The card shows **UDP streaming is active** and your `IP:PORT` as the destination. To change it later, use **Update target**. **Stop streaming** turns the feed off.

<figure><img src="../../.gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Confirm that shreds arrive

Before writing any code, check the network path. `tcpdump` shows packets as they hit the network interface:

```bash
sudo tcpdump -i any udp port 8001 -c 20
```

Expected output:

{% code overflow="wrap" %}
```bash
09:43:31.005212 eth0  In  IP 104.204.140.84.22103 > <YOUR-SERVER>.8001: UDP, length 1203
09:43:31.006050 eth0  In  IP 104.204.140.84.37395 > <YOUR-SERVER>.8001: UDP, length 1228
...
20 packets captured
0 packets dropped by kernel
```
{% endcode %}

The two packet sizes are the two shred types:

| Size       | Shred type   | Contents                                                |
| ---------- | ------------ | ------------------------------------------------------- |
| 1203 bytes | Data shred   | A fragment of serialized ledger entries (transactions)  |
| 1228 bytes | Coding shred | Erasure-coding parity, used to rebuild lost data shreds |

To watch the packet rate live, install `pv` and pipe `tcpdump` into it. Press `Ctrl + C` to stop:

```bash
sudo apt install -y pv
sudo tcpdump -i any udp port 8001 -l -q | pv -l -r -i 1 > /dev/null
```

A rate in the thousands per second, such as `[3.60k/s]`, is normal for mainnet.

{% hint style="warning" %}
If no packets appear, the problem is the network path, not the decoder. Check the firewall rules from step 1 and the destination in the dashboard.
{% endhint %}
{% endstep %}

{% step %}
### Raise the UDP receive buffer

Shred traffic arrives in bursts. A small kernel buffer drops packets during spikes before the listener reads them. Raise the limit to 64 MB and keep it across reboots:

```bash
echo "net.core.rmem_max=67108864" | sudo tee /etc/sysctl.d/99-shreds.conf
sudo sysctl --system
```
{% endstep %}
{% endstepper %}

## Decode the shreds

Raw shreds are binary fragments. One shred holds about 1 KB of a larger serialized structure, so a listener has to collect the fragments for each slot, reorder them, and deserialize the result into ledger entries. The decoder below does this with Solana's own Rust types.

{% hint style="info" %}
The full source is in the GetBlock guides repository: [getblock-shred-decoder](https://github.com/GetBlock-io/guides/tree/main/getblock-shred-decoder). To skip the copy-paste steps, clone it and go straight to **Run it**:

```bash
git clone https://github.com/GetBlock-io/guides.git
cd guides/getblock-shred-decoder
```

A Go alternative, [shreds-decoder-example](https://github.com/GetBlock-io/guides/tree/main/shreds-decoder-example), uses only the Go standard library and prints per-second statistics (decoded slots, transactions, duplicates, errors) instead of individual transactions. It is a better starting point for monitoring feed health; the Rust decoder in this guide is a better starting point for acting on individual transactions.
{% endhint %}

{% stepper %}
{% step %}
### Install Rust and build tools

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source ~/.cargo/env
sudo apt install -y build-essential pkg-config libssl-dev
```
{% endstep %}

{% step %}
### Create the project

```bash
cargo new getblock-shred-decoder && cd getblock-shred-decoder
```

Replace the contents of `Cargo.toml`:

{% code title="Cargo.toml" %}
```toml
[package]
name = "getblock-shred-decoder"
version = "0.1.0"
edition = "2021"

[dependencies]
solana-sdk = "2.2"
bincode = "1.3"
serde = { version = "1", features = ["derive"] }
socket2 = "0.5"

[profile.release]
opt-level = 3
```
{% endcode %}
{% endstep %}

{% step %}
### Add the decoder

Replace `src/main.rs`:

{% code title="src/main.rs" overflow="wrap" lineNumbers="true" %}
```rust
//! GetBlock Solana Shred Streams decoder.
//!
//! Listens on a UDP port, reassembles data shreds into entry batches,
//! and prints every non-vote transaction (slot, signature, programs) live.
//!
//! Usage:
//!   cargo run --release -- 0.0.0.0:8001
//!   cargo run --release -- 0.0.0.0:8001 --votes      # include vote transactions

use serde::Deserialize;
use socket2::{Domain, Protocol, Socket, Type};
use solana_sdk::transaction::VersionedTransaction;
use std::collections::{BTreeMap, BTreeSet, HashMap};
use std::net::{SocketAddr, UdpSocket};
use std::time::{Duration, Instant};

// ---- Shred wire format (Agave) -------------------------------------------
// Common header (83 bytes):
//   signature [64] | variant u8 | slot u64 | index u32 | version u16 | fec_set_index u32
// Data header (5 bytes):
//   parent_offset u16 | flags u8 | size u16
const OFF_VARIANT: usize = 64;
const OFF_SLOT: usize = 65;
const OFF_INDEX: usize = 73;
const OFF_FLAGS: usize = 85;
const OFF_SIZE: usize = 86;
const DATA_HEADERS_LEN: usize = 88;

const DATA_COMPLETE_SHRED: u8 = 0b0100_0000;
const VOTE_PROGRAM: &str = "Vote111111111111111111111111111111111111111";
const SLOTS_TO_KEEP: u64 = 64;

/// One ledger entry. Its bincode layout matches `solana_entry::entry::Entry`.
#[derive(Deserialize)]
struct Entry {
    #[allow(dead_code)]
    num_hashes: u64,
    #[allow(dead_code)]
    hash: [u8; 32],
    transactions: Vec<VersionedTransaction>,
}

struct DataShred<'a> {
    slot: u64,
    index: u32,
    data_complete: bool,
    payload: &'a [u8],
}

fn is_data_shred(variant: u8) -> bool {
    // Legacy data = 0xA5. Merkle data = 0x8_, chained = 0x9_, resigned chained = 0xB_.
    variant == 0xA5 || matches!(variant & 0xF0, 0x80 | 0x90 | 0xB0)
}

fn parse_data_shred(pkt: &[u8]) -> Option<DataShred<'_>> {
    if pkt.len() < DATA_HEADERS_LEN || !is_data_shred(pkt[OFF_VARIANT]) {
        return None; // coding shreds (erasure parity) are skipped
    }
    let slot = u64::from_le_bytes(pkt[OFF_SLOT..OFF_SLOT + 8].try_into().ok()?);
    let index = u32::from_le_bytes(pkt[OFF_INDEX..OFF_INDEX + 4].try_into().ok()?);
    let flags = pkt[OFF_FLAGS];
    let size = u16::from_le_bytes(pkt[OFF_SIZE..OFF_SIZE + 2].try_into().ok()?) as usize;
    if size < DATA_HEADERS_LEN || size > pkt.len() {
        return None;
    }
    Some(DataShred {
        slot,
        index,
        data_complete: flags & DATA_COMPLETE_SHRED != 0,
        payload: &pkt[DATA_HEADERS_LEN..size],
    })
}

/// Shreds collected for one slot.
#[derive(Default)]
struct SlotState {
    shreds: BTreeMap<u32, Vec<u8>>,
    completes: BTreeSet<u32>, // indices flagged DATA_COMPLETE
    decoded: BTreeSet<u32>,   // batch end-indices already decoded
}

impl SlotState {
    /// Decode every batch whose shreds are all present. A batch runs from the
    /// shred after the previous DATA_COMPLETE shred up to the next one.
    fn try_decode(&mut self) -> Vec<Vec<Entry>> {
        let mut out = Vec::new();
        let mut start = 0u32;
        for &end in &self.completes {
            if !self.decoded.contains(&end) && (start..=end).all(|i| self.shreds.contains_key(&i)) {
                let mut buf = Vec::new();
                for i in start..=end {
                    buf.extend_from_slice(&self.shreds[&i]);
                }
                if let Ok(entries) = bincode::deserialize::<Vec<Entry>>(&buf) {
                    out.push(entries);
                }
                self.decoded.insert(end);
            }
            start = end + 1;
        }
        out
    }
}

fn bind(addr: &str) -> std::io::Result<UdpSocket> {
    let addr: SocketAddr = addr.parse().expect("listen address like 0.0.0.0:8001");
    let sock = Socket::new(Domain::for_address(addr), Type::DGRAM, Some(Protocol::UDP))?;
    // A large receive buffer absorbs bursts. Raise net.core.rmem_max to let this take full effect.
    let _ = sock.set_recv_buffer_size(64 * 1024 * 1024);
    sock.set_reuse_address(true)?;
    sock.bind(&addr.into())?;
    Ok(sock.into())
}

fn short(s: &str) -> String {
    if s.len() > 12 { format!("{}…", &s[..12]) } else { s.to_string() }
}

fn main() -> std::io::Result<()> {
    let args: Vec<String> = std::env::args().collect();
    let listen = args.get(1).map(String::as_str).unwrap_or("0.0.0.0:8001");
    let show_votes = args.iter().any(|a| a == "--votes");

    let sock = bind(listen)?;
    eprintln!("Listening for GetBlock shreds on udp://{listen} (Ctrl+C to stop)");

    let mut slots: HashMap<u64, SlotState> = HashMap::new();
    let mut highest_slot = 0u64;
    let mut buf = [0u8; 1500];
    let (mut pkts, mut data_pkts, mut txs, mut votes) = (0u64, 0u64, 0u64, 0u64);
    let mut last_stats = Instant::now();

    loop {
        let (n, _) = sock.recv_from(&mut buf)?;
        pkts += 1;

        if let Some(shred) = parse_data_shred(&buf[..n]) {
            data_pkts += 1;
            if shred.slot + SLOTS_TO_KEEP < highest_slot {
                continue; // too old, already pruned
            }
            highest_slot = highest_slot.max(shred.slot);

            let state = slots.entry(shred.slot).or_default();
            state.shreds.entry(shred.index).or_insert_with(|| shred.payload.to_vec());
            if shred.data_complete {
                state.completes.insert(shred.index);
            }

            for entries in state.try_decode() {
                for tx in entries.iter().flat_map(|e| &e.transactions) {
                    let keys = tx.message.static_account_keys();
                    let programs: Vec<String> = tx
                        .message
                        .instructions()
                        .iter()
                        .filter_map(|ix| keys.get(ix.program_id_index as usize))
                        .map(|p| p.to_string())
                        .collect();
                    let is_vote = programs.iter().any(|p| p == VOTE_PROGRAM);
                    if is_vote {
                        votes += 1;
                        if !show_votes {
                            continue;
                        }
                    }
                    txs += 1;
                    let sig = tx.signatures.first().map(|s| s.to_string()).unwrap_or_default();
                    let mut uniq: Vec<String> = Vec::new();
                    for p in programs.iter().map(|p| short(p)) {
                        if !uniq.contains(&p) {
                            uniq.push(p);
                        }
                    }
                    println!("slot {}  {}  programs: {}", shred.slot, sig, uniq.join(", "));
                }
            }
        }

        // Drop old slots so memory stays flat.
        if slots.len() > SLOTS_TO_KEEP as usize * 2 {
            slots.retain(|s, _| s + SLOTS_TO_KEEP >= highest_slot);
        }

        if last_stats.elapsed() >= Duration::from_secs(10) {
            eprintln!(
                "[stats] packets {pkts} | data shreds {data_pkts} | txs shown {txs} | votes {votes} | tracking {} slots | latest slot {highest_slot}",
                slots.len()
            );
            last_stats = Instant::now();
        }
    }
}
```
{% endcode %}
{% endstep %}

{% step %}
### Run it

```bash
cargo run --release -- 0.0.0.0:8001
```

The first build downloads and compiles the Solana crates, which takes a few minutes. After that, the listener starts and transactions scroll past:

{% code overflow="wrap" %}
```bash
Listening for GetBlock shreds on udp://0.0.0.0:8001 (Ctrl+C to stop)
slot 482566853  5oRvcNfFQE83foVLrkgpFVUiPvtXk1taaBwX3Qk28wXtPCPEKJgsiDxsQ9szZZsZ5ifwbfBzBSX1it8t3DxAoCdm  programs: ATokenGPvbdG…, pAMMBay6oceH…, TokenkegQfeZ…
slot 482566853  41vKcGtBBTBeDWGTrwvyjDTBRnqPFzSB2s5YEEvDDy9haQ6se3DVdnW4YerGZwiGWbtwSb5winGnpGfde4rhWQqB  programs: ComputeBudge…, dammHkt7jmyt…
```
{% endcode %}

Each line is one transaction: the slot, the first signature, and the programs its instructions call. Every 10 seconds, a `[stats]` line on stderr reports total packets, data shreds, transactions shown, votes skipped, and the latest slot. Add `--votes` to include validator vote transactions, which are hidden by default because they make up most of the traffic.
{% endstep %}

{% step %}
### Check a transaction on-chain

Copy a signature from the output and search for it on an explorer such as [Solscan](https://solscan.io) a few seconds later. It shows whether the transaction landed and whether it succeeded. Some transactions you see never land: shreds show intent before execution.
{% endstep %}
{% endstepper %}

## How the decoder works

For every UDP packet, the listener:

1. **Reads the shred header.** The first 88 bytes of a data shred hold its signature, variant, slot, index, flags, and payload size.
2. **Skips coding shreds.** The variant byte separates data shreds from coding shreds.
3. **Stores data shreds by slot and index.** UDP does not guarantee order, so fragments wait until their batch is complete. Duplicates are ignored.
4. **Waits for the `DATA_COMPLETE` flag.** It marks the last shred of a batch of entries. When every shred from the previous batch boundary up to it is present, the batch is complete.
5. **Deserializes the batch.** The joined payloads are a `bincode`-encoded `Vec<Entry>`. Each entry carries a list of `VersionedTransaction`.
6. **Prints the transactions** and drops slots older than 64 behind the newest, so memory stays flat.

| Header field  | Offset (bytes) | Type     |
| ------------- | -------------- | -------- |
| Signature     | 0              | 64 bytes |
| Variant       | 64             | `u8`     |
| Slot          | 65             | `u64`    |
| Index         | 73             | `u32`    |
| Version       | 77             | `u16`    |
| FEC set index | 79             | `u32`    |
| Parent offset | 83             | `u16`    |
| Flags         | 85             | `u8`     |
| Size          | 86             | `u16`    |

## Run it in the background

To keep the listener running after you log out, build once and register it as a `systemd` service:

```bash
cargo build --release
sudo cp target/release/getblock-shred-decoder /usr/local/bin/
```

{% code title="/etc/systemd/system/shred-decoder.service" %}
```ini
[Unit]
Description=GetBlock Shreds Streaming decoder
After=network-online.target

[Service]
ExecStart=/usr/local/bin/getblock-shred-decoder 0.0.0.0:8001
Restart=always

[Install]
WantedBy=multi-user.target
```
{% endcode %}

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now shred-decoder
journalctl -u shred-decoder -f
```

## Troubleshooting

| Symptom                                    | Cause                                                 | Fix                                                                                                         |
| ------------------------------------------ | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `tcpdump` shows no packets                 | Firewall blocks UDP, or the dashboard target is wrong | Open the UDP port in both the OS and the provider firewall; check the destination on the **Connection** tab |
| Packets arrived earlier, now nothing       | The plan or trial expired, or streaming was stopped   | Check the plan status in the dashboard and click **Extend** if needed                                       |
| `Permission denied` on start               | Port below 1024 without root                          | Use a port above 1024, or run as root                                                                       |
| `Address already in use`                   | Another process holds the port                        | Stop the other process, or pick a different port and update the target                                      |
| Stats show data shreds but no transactions | Every batch is missing at least one shred             | Raise the receive buffer (step 4 of setup) and check for packet loss with `netstat -su`                     |

## Limitations of this example

* **No erasure recovery.** The listener skips coding shreds, so a batch with one lost data shred is skipped. Production systems rebuild lost data shreds from the coding shreds with Reed-Solomon decoding.
* **No signature verification.** The listener does not check that each shred is signed by the slot leader.
* **Pre-execution data.** A printed transaction may still fail or never land. Confirm outcomes through [RPC](https://docs.getblock.io/api-reference/solana-sol) or [Yellowstone gRPC](https://docs.getblock.io/add-ons/yellowstone-grpc-api).
