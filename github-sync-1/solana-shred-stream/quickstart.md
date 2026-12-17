---
description: >-
  Register your server with GetBlock Solana Shreds Streaming, open a UDP port,
  and confirm that raw shreds reach your machine.
---

# Quickstart

This guide takes you from an empty server to a live stream of Solana shreds arriving from GetBlock. It covers the network side only: opening a port, registering the server, and confirming delivery. To turn the shreds into transactions, continue with the [Decoder](decoder.md) guide.

```mermaid
flowchart LR
    L[Solana leader] -->|shreds| G[GetBlock<br/>eu-central-1]
    G -->|UDP push| S[Your server<br/>UDP port]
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

<figure><img src="../.gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>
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

## Next step

Shreds are binary fragments, not readable transactions. The [Decoder](decoder.md) guide builds a Rust listener that reassembles them and prints every transaction live.

## Troubleshooting

| Symptom                              | Cause                                                 | Fix                                                                                                         |
| ------------------------------------ | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `tcpdump` shows no packets           | Firewall blocks UDP, or the dashboard target is wrong | Open the UDP port in both the OS and the provider firewall; check the destination on the **Connection** tab |
| Packets arrived earlier, now nothing | The plan or trial expired, or streaming was stopped   | Check the plan status in the dashboard and click **Extend** if needed                                       |
