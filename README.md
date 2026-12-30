<h1 align="center">Jito ShredStream Alternative: Migrate and Benchmark Solana Shred Feeds Before You Cut Over</h1>

<p align="center">
  <b>Replace jito-shredstream-proxy with a Jito-compatible shred feed, and prove the new feed is at least as fast before you switch.</b><br>
  <sub>A migration checklist, two dependency-free Python tools for checking and racing shred feeds, firewall rules and UDP buffer tuning. Built by <a href="https://nolimitnodes.com">NoLimitNodes</a>, works with any feed that sends standard Solana shreds.</sub>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square"></a>
  <a href="#repo-layout"><img alt="Python 3.9+" src="https://img.shields.io/badge/python-3.9%2B-blue?style=flat-square"></a>
  <a href="#whats-in-the-kit"><img alt="No third-party dependencies" src="https://img.shields.io/badge/dependencies-none-green?style=flat-square"></a>
  <a href="https://nolimitnodes.com"><img alt="Powered by NoLimitNodes" src="https://img.shields.io/badge/powered%20by-NoLimitNodes-FBDE00?style=flat-square&labelColor=000000"></a>
  <a href="#how-it-works"><img alt="UDP shreds" src="https://img.shields.io/badge/transport-UDP%20shreds-brightgreen?style=flat-square"></a>
  <a href="https://solana.com"><img alt="Solana Mainnet" src="https://img.shields.io/badge/solana-mainnet-9945FF?style=flat-square"></a>
</p>

<p align="center">
  <a href="#quickstart-confirm-a-new-shred-feed-is-arriving">Quickstart</a> ·
  <a href="#whats-in-the-kit">Kit</a> ·
  <a href="#jito-shredstream-settings-mapped-to-a-replacement-feed">Settings map</a> ·
  <a href="#comparing-two-shred-feeds">Compare feeds</a> ·
  <a href="#tool-reference">Tool reference</a> ·
  <a href="#push-feed-vs-proxy-when-to-pick-which">Push vs proxy</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## What this is

This repo is a **Jito ShredStream alternative** migration kit. It gives you a step-by-step checklist and the tools to move a `jito-shredstream-proxy` setup to another Solana shred feed, then measure the new feed against the old one before you cut over. Jito's documentation announced that ShredStream would be **shut down on September 5, 2026**. If your bot, validator or indexer still depends on `jito-shredstream-proxy`, this kit helps you replace it with a feed that sends shreds in the same wire format, such as [NoLimitNodes Shredstream](https://nolimitnodes.com/products/shredstream).

Everything is plain Python 3.9+ with no third-party packages. `shred_sniff.py` confirms a feed is arriving and how far it runs ahead of RPC. `shred_compare.py` races two feeds on the same host and tells you which one delivers each shred first, by how many milliseconds, and which one drops shreds. If you would rather keep running the proxy itself, see the companion repos [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup) and [shredstream-proxy](https://github.com/no-limit-nodes/shredstream-proxy).

**If you've been looking for any of these, you're in the right place:**

- A **Jito ShredStream alternative** after the September 5, 2026 shutdown
- A **jito-shredstream-proxy replacement** that keeps your shred-parsing code unchanged
- A way to **compare Solana shred feeds** and see which provider is faster
- A **Solana shred latency test** that measures win rate, median lead and p90 lead in milliseconds
- A **shred packet loss check** that shows which feed is missing shreds
- A **Solana shred header parser** in pure Python (slot, index, version, FEC set, data/code, legacy/merkle)
- **UDP firewall rules for a shred feed** (ufw, iptables, nftables)
- **sysctl UDP buffer settings** that stop the kernel from dropping shred bursts
- A **Jito ShredStream migration checklist** with no gap in coverage

## Who this is for

- **Trading bot and MEV teams** whose strategies read raw shreds from `jito-shredstream-proxy` today
- **Validator and RPC operators** who forwarded shreds to their TVU port through the proxy
- **Indexer and data engineers** who need to confirm a new shred source is complete before switching
- **Infrastructure engineers** evaluating two shred providers, or two regions of one provider, side by side

## Quickstart: confirm a new shred feed is arriving

You need a Linux server with a **public IPv4 address**. Shreds are pushed to you over UDP and cannot reach a host behind NAT.

```bash
git clone https://github.com/no-limit-nodes/jito-shredstream-alternative
cd jito-shredstream-alternative

# 1. Raise UDP receive buffers (Linux)
sudo cp tuning/99-shreds.conf /etc/sysctl.d/ && sudo sysctl --system

# 2. Open the UDP port your new feed sends to
sudo PORT=20000 ./firewall/ufw.sh

# 3. Confirm shreds are arriving
python3 tools/shred_sniff.py --listen 0.0.0.0:20000 --rpc https://your-rpc-endpoint
```

Expected output once the feed is live:

```text
listening on 0.0.0.0:20000 (Ctrl-C to stop)
   ##### pkt/s     ##.# Mbit/s  data ####  code ####  invalid 0  slots 12  newest 3########  rpc 3########  shred lead +1 slots
```

If you see `no packets yet`, check the destination IP:port registered with your provider, the host firewall, and your cloud security group.

Run the unit tests for the shred parser and the feed comparator with:

```bash
python3 -m unittest discover -s tests
```

## What's in the kit

| Path | What it does |
|---|---|
| [`docs/MIGRATION.md`](docs/MIGRATION.md) | 7-step migration checklist from Jito ShredStream to a new shred feed |
| [`tools/shred_sniff.py`](tools/shred_sniff.py) | Checks that a new feed is arriving: packets/s, Mbit/s, slots, data/code mix, lead over RPC |
| [`tools/shred_compare.py`](tools/shred_compare.py) | Runs two feeds side by side and reports which delivers each shred first, by how many ms, and which feed misses shreds |
| [`tools/shredlib.py`](tools/shredlib.py) | Dependency-free parser for the common shred header (slot, index, version, FEC set, data/code, legacy/merkle) |
| [`tools/fake_feeds.py`](tools/fake_feeds.py) | Sends synthetic shreds so you can try the tools without a live feed |
| [`firewall/`](firewall) | `ufw`, `iptables` and `nftables` rules for opening the shred UDP port |
| [`tuning/99-shreds.conf`](tuning/99-shreds.conf) | `sysctl` UDP buffer settings that stop the kernel from dropping shred bursts |
| [`tests/test_shredlib.py`](tests/test_shredlib.py) | Unit tests for variant classification, header parsing, the comparator and percentiles |

## Jito ShredStream settings mapped to a replacement feed

| `jito-shredstream-proxy` setting | What it did | With NoLimitNodes Shredstream |
|---|---|---|
| `BLOCK_ENGINE_URL` | Where the proxy authenticated and fetched shreds | Not needed: there is no proxy to run. Shreds are pushed straight to your server. |
| `AUTH_KEYPAIR` + Discord approval | Access control | An NLN account and plan ([sign up](https://app.nolimitnodes.com/register)) |
| `DEST_IP_PORTS` | Where the proxy forwarded shreds | **Destinations**: public `IPv4:port` pairs, each verified with a UDP challenge |
| `SRC_BIND_PORT` (default 20000) | UDP port the proxy listened on | Any UDP port you choose for each destination |
| `GRPC_SERVICE_PORT` | Optional decoded entries over gRPC | Raw shreds only. Deshred them yourself, or use a decoded gRPC stream for transactions. |

Your consumer reads the same Jito-compatible shred format, so in most setups the only code change is the port it listens on. On NoLimitNodes, the Ultra plan includes 1 shred destination and Enterprise includes 2. Extra destinations are $100/month each, up to 5 per account. See [pricing](https://nolimitnodes.com/pricing) for current terms.

Setup docs: [Shredstream setup](https://nolimitnodes.com/docs/api-reference/shredstream/setup) and [firewall configuration](https://nolimitnodes.com/docs/api-reference/shredstream/firewall).

## Comparing two shred feeds

Point two feeds at two ports on the **same host**: your old and new provider, two providers, or two regions of one provider. Then run:

```bash
python3 tools/shred_compare.py --a 0.0.0.0:20000 --b 0.0.0.0:20001 --names old,new --duration 1800
```

```text
[  1800.0s] shreds on both feeds: ...
  feed         packets  only here    first   win %  median lead  p90 lead
  old              ...        ...      ...     ...          ...       ...
  new              ...        ...      ...     ...          ...       ...
```

- **first / win %**: how often this feed delivered a shared shred first
- **median / p90 lead**: how far ahead this feed was when it won
- **only here**: shreds this feed delivered that the other never did. A high number on one side means the other feed is losing shreds.

A shred is matched across feeds by `(slot, data|code, index)`. Both sockets are read by one loop on one clock, so the timings can be compared directly. Run it for at least 30 minutes, and during busy hours, before you decide.

To try the tool without a feed:

```bash
cd tools
python3 shred_compare.py --a 127.0.0.1:21000 --b 127.0.0.1:21001 --names old,new --duration 8 &
python3 fake_feeds.py --a 127.0.0.1:21000 --b 127.0.0.1:21001 --b-lead-ms 3 --a-loss 0.05
```

## Migration checklist

The full checklist is in [`docs/MIGRATION.md`](docs/MIGRATION.md). In short:

1. **List what you run today**: hosts and `DESIRED_REGIONS`, every `DEST_IP_PORTS` consumer, whether `GRPC_SERVICE_PORT` is set, and which UDP port each reader listens on.
2. **Pick a replacement and a destination**: a feed with the same shred wire format, one destination per receiving server, each with a public IPv4 address and a UDP port.
3. **Prepare the host**: raise UDP buffers, open the port on the host firewall and in your cloud security group (the most common reason no packets arrive), and allow only provider source IPs if they are published (`SOURCES=`).
4. **Register and verify the destination**: add the `IPv4:port` in your provider dashboard, complete the UDP challenge, and check `shred_sniff.py` shows rising packets/s and slots with `invalid 0`.
5. **Compare before cutting over**: run old and new feeds on two ports, check win %, median and p90 lead and "only here", and repeat during peak hours. If the old feed is already gone, compare against a second provider or region, or use `shred_sniff.py --rpc`.
6. **Cut over**: re-point each consumer (or move the new feed to the old port), switch `GRPC_SERVICE_PORT` readers to a deshred step or a decoded stream, and remove `jito-shredstream-proxy` from systemd, Docker or Kubernetes.
7. **Monitor**: alert when packets/s drops to zero, watch the shred slot vs RPC slot gap, and re-run `shred_compare.py` after any provider, region or server change.

## Tool reference

### `tools/shred_sniff.py`

| Flag | Default | Meaning |
|---|---|---|
| `--listen` | `0.0.0.0:20000` | UDP address the feed sends to |
| `--interval` | `5` | Seconds between report lines |
| `--duration` | `0` | Seconds to run (`0` = until Ctrl-C) |
| `--rpc` | none | Optional RPC URL. Compares the newest shred slot with the RPC's `processed` slot from `getSlot` |

Each report line shows packets/s, Mbit/s, data and code shred counts, invalid packets, distinct slots and the newest slot. With `--rpc` it adds the RPC slot and the shred lead in slots.

### `tools/shred_compare.py`

| Flag | Default | Meaning |
|---|---|---|
| `--a` | required | Listen address for feed A, for example `0.0.0.0:20000` |
| `--b` | required | Listen address for feed B, for example `0.0.0.0:20001` |
| `--names` | `A,B` | Labels for the two feeds, for example `jito,nln` |
| `--duration` | `0` | Seconds to run (`0` = until Ctrl-C) |
| `--interval` | `10` | Seconds between reports |
| `--json` | off | Print reports as JSON lines |

### `tools/fake_feeds.py`

| Flag | Default | Meaning |
|---|---|---|
| `--a`, `--b` | required | Addresses to send synthetic feeds A and B to |
| `--slots` | `20` | Number of slots to send |
| `--shreds-per-slot` | `200` | Shreds per slot |
| `--b-lead-ms` | `2.0` | How far feed B runs ahead of feed A |
| `--a-loss`, `--b-loss` | `0.0` | Fraction of shreds each feed drops |

### Firewall and tuning

- `sudo PORT=20000 ./firewall/ufw.sh` opens the UDP port with ufw. Add `SOURCES="1.2.3.4 5.6.7.8"` to allow only your provider's source IPs.
- `sudo PORT=20000 [SOURCES="..."] ./firewall/iptables.sh` does the same with iptables. The rule is not persistent: save it with `iptables-save` or `netfilter-persistent`.
- `firewall/nftables.conf` is a snippet for your `inet filter` table. Replace `20000` with your shred port and load it with `sudo nft -f /etc/nftables.conf`.
- `tuning/99-shreds.conf` sets `net.core.rmem_max` and `net.core.rmem_default` to `134217728` and `net.core.netdev_max_backlog` to `50000`. Check for drops with `netstat -su | grep -i "receive buffer errors"`.

## Use cases

### Migrating off Jito ShredStream

- Replace `jito-shredstream-proxy` with a push feed and re-point consumers with no gap in coverage
- Find every consumer of `DEST_IP_PORTS` and `GRPC_SERVICE_PORT` before you switch

### Choosing a shred provider

- Race two providers, or two regions, on one host and compare win %, median lead and p90 lead
- Spot a feed that loses shreds from its "only here" count

### Operating a shred receiver

- Confirm a new destination is live after the UDP challenge
- Alert when packets/s falls to zero or the shred slot falls behind RPC
- Stop kernel-level UDP drops with larger receive buffers

## How it works

A Solana leader splits each block into shreds and sends them out through Turbine. A shred feed forwards those UDP packets to your server. `shredlib.py` reads only the 83-byte common header: a 64-byte signature, a 1-byte variant (legacy or merkle, data or code), then slot (u64), index (u32), shred version (u16) and FEC set index (u32), all little endian. Packets that are too short or have an unknown variant are counted as invalid.

`shred_compare.py` binds both feeds' sockets in one `selectors` loop and timestamps each packet with one monotonic clock. The first time a `(slot, kind, index)` key appears, the feed that sent it is recorded. When the same key arrives on the other feed, the first feed gets a win and the gap is recorded as its lead. Duplicates on the same feed are not counted as wins, and the key table is bounded so memory stays flat on long runs.

## Push feed vs proxy: when to pick which

NoLimitNodes offers two ways to get Jito-format shreds after the shutdown. Both are documented in these repos and on the product pages.

- **Pick a push feed ([NoLimitNodes Shredstream](https://nolimitnodes.com/products/shredstream))** when you want nothing extra to run. Shreds are sent straight to verified `IPv4:port` destinations, and this repo is the kit for that path. It delivers raw shreds only, so readers of the proxy's gRPC entries need their own deshred step or a decoded stream.
- **Pick the proxy ([NoLimitNodes Jito Shreds](https://nolimitnodes.com/products/jito-shreds))** when you want to keep `jito-shredstream-proxy`, your auth keypair and your `--dest-ip-ports` as they are, and only change `--block-engine-url`. The proxy can also serve decoded entries with `--grpc-service-port`. See [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup) for install files and [shredstream-proxy](https://github.com/no-limit-nodes/shredstream-proxy) for the source.

For a deeper side-by-side, read [Jito ShredStream vs NoLimitNodes](https://nolimitnodes.com/compare/jito-shredstream-vs-nolimitnodes) and [Shredstream vs Yellowstone gRPC](https://nolimitnodes.com/compare/shredstream-vs-yellowstone-grpc).

## Repo layout

```text
jito-shredstream-alternative/
├── LICENSE
├── README.md
├── docs/
│   └── MIGRATION.md          # 7-step migration checklist
├── firewall/
│   ├── iptables.sh           # open the shred UDP port (iptables)
│   ├── nftables.conf         # nftables snippet
│   └── ufw.sh                # open the shred UDP port (ufw)
├── tests/
│   └── test_shredlib.py      # unit tests (python3 -m unittest discover -s tests)
├── tools/
│   ├── fake_feeds.py         # synthetic shreds for demos
│   ├── shred_compare.py      # race two feeds
│   ├── shred_sniff.py        # check one feed
│   └── shredlib.py           # shred header parser + comparator
└── tuning/
    └── 99-shreds.conf        # sysctl UDP buffer settings
```

## FAQ

<details>
<summary><b>Is Jito ShredStream really shutting down?</b></summary>

Jito's low-latency transaction feed docs announced a shutdown date of September 5, 2026 and pointed users to alternatives. Check [docs.jito.wtf](https://docs.jito.wtf/lowlatencytxnfeed/) for the current status. If your stack still runs `jito-shredstream-proxy` against Jito's block engine, plan a replacement feed and use this kit to verify it before you cut over.
</details>

<details>
<summary><b>What are Jito shreds?</b></summary>

They are standard Solana shreds: the roughly 1.2 KB UDP packets a leader splits each block into and sends out through Turbine. ShredStream forwarded them to subscribers before they reached most of the network. Any feed that sends the same packets is a drop-in source for code that parses them. More in [What are Jito shreds?](https://nolimitnodes.com/blog/what-are-jito-shreds)
</details>

<details>
<summary><b>Do I need to change my shred-parsing code?</b></summary>

Usually not. If your code reads shred packets from a UDP port today, point it at the new port, or move the new feed to the old port. If you relied on the proxy's decoded gRPC entries from `GRPC_SERVICE_PORT`, you need a deshred step or a decoded transaction stream instead. See [how to decode Jito shreds](https://nolimitnodes.com/blog/decode-jito-shreds).
</details>

<details>
<summary><b>How do I compare two Solana shred providers?</b></summary>

Send both feeds to two UDP ports on the same server and run `shred_compare.py --a 0.0.0.0:20000 --b 0.0.0.0:20001`. It matches shreds by slot, kind and index, then reports win rate, median and p90 lead in milliseconds, and shreds only one feed delivered. Run it for at least 30 minutes, including busy hours.
</details>

<details>
<summary><b>Can I run the old and new feeds at the same time?</b></summary>

Yes, on different ports. That is exactly what `shred_compare.py` is for. Keep the old feed on its current port, point the new one at a second port, and compare them on one host. Cut over once the new feed wins the comparison or matches your current latency, then remove the old proxy so it does not restart.
</details>

<details>
<summary><b>Does this work behind NAT or on a home connection?</b></summary>

No. Shreds are pushed to you over UDP, so you need a server with a public IPv4 address and an open UDP port, both on the host firewall and in your cloud security group. A blocked security group is the most common reason `shred_sniff.py` prints `no packets yet` after a destination is registered.
</details>

<details>
<summary><b>Why is my server dropping shreds?</b></summary>

Shreds arrive in bursts, and a default Linux UDP receive buffer is too small to absorb them, so the kernel drops packets before your program reads them. Install `tuning/99-shreds.conf` to raise `rmem_max` and `rmem_default` to 128 MiB, then check `netstat -su` for receive buffer errors. The comparator's "only here" count also exposes loss.
</details>

<details>
<summary><b>What does a Jito ShredStream alternative cost?</b></summary>

On NoLimitNodes Shredstream, the Ultra plan includes 1 shred destination and Enterprise includes 2, with extra destinations at $100/month each, up to 5 per account. The proxy-based Jito Shreds product is $100/month with a 2-hour trial per account. See [pricing](https://nolimitnodes.com/pricing) and [Jito shreds pricing](https://nolimitnodes.com/blog/jito-shreds-pricing) for current terms before you plan a migration.
</details>

## Learn more on NoLimitNodes Academy

- [Ways to get real-time Solana data, compared](https://nolimitnodes.com/academy/ways-to-get-real-time-solana-data-compared): where raw shreds sit next to gRPC, WebSocket and decoded streams.
- [Solana slots, blocks and commitment explained](https://nolimitnodes.com/academy/solana-slots-blocks-commitment-explained): background for the shred slot vs RPC `processed` slot check in `shred_sniff.py`.
- [What is a Solana RPC node?](https://nolimitnodes.com/academy/what-is-a-solana-rpc-node): the RPC side of the lead-over-RPC comparison.
- [NoLimitNodes Academy](https://nolimitnodes.com/academy): all guides, workbooks and walkthroughs.

## Contributing

Issues and pull requests are welcome. Keep the tools standard-library only so they run anywhere Python 3.9+ runs, and add a test in `tests/test_shredlib.py` for parser or comparator changes.

## License

MIT. See [LICENSE](./LICENSE).

## Related resources

**NoLimitNodes**

- [NoLimitNodes Shredstream](https://nolimitnodes.com/products/shredstream): Jito-compatible Solana shred feed
- [NoLimitNodes Jito Shreds](https://nolimitnodes.com/products/jito-shreds): the gateway for `jito-shredstream-proxy`
- [Shredstream docs](https://nolimitnodes.com/docs/api-reference/shredstream/overview), [setup](https://nolimitnodes.com/docs/api-reference/shredstream/setup), [firewall](https://nolimitnodes.com/docs/api-reference/shredstream/firewall) and [troubleshooting](https://nolimitnodes.com/docs/api-reference/shredstream/troubleshooting)
- [Jito ShredStream vs NoLimitNodes](https://nolimitnodes.com/compare/jito-shredstream-vs-nolimitnodes) and [Shredstream vs Yellowstone gRPC](https://nolimitnodes.com/compare/shredstream-vs-yellowstone-grpc)

**Blog**

- [Jito ShredStream alternative](https://nolimitnodes.com/blog/jito-shredstream-alternative)
- [Solana Shredstream guide](https://nolimitnodes.com/blog/solana-shredstream-guide)
- [Jito shredstream proxy stopped working](https://nolimitnodes.com/blog/jito-shredstream-proxy-stopped-working)
- [Jito shredstream proxy setup](https://nolimitnodes.com/blog/jito-shredstream-proxy-setup)
- [How to decode Jito shreds](https://nolimitnodes.com/blog/decode-jito-shreds)
- [Jito shreds pricing](https://nolimitnodes.com/blog/jito-shreds-pricing)

**Companion repos**

- [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup): install script, systemd unit, Docker command and health check for the proxy
- [shredstream-proxy](https://github.com/no-limit-nodes/shredstream-proxy): the NoLimitNodes fork of `jito-labs/shredstream-proxy`
- [pumpfun-sniper-bot](https://github.com/no-limit-nodes/pumpfun-sniper-bot) and [solana-copy-trading-bot](https://github.com/no-limit-nodes/solana-copy-trading-bot): trading bots built on NoLimitNodes streams

**External**

- [Jito low-latency transaction feed docs](https://docs.jito.wtf/lowlatencytxnfeed/)
- [jito-labs/shredstream-proxy](https://github.com/jito-labs/shredstream-proxy)
- [Solana documentation](https://solana.com/docs)

Need help planning a migration? [Talk to the NoLimitNodes team](https://nolimitnodes.com/talk-to-sales).

## Related repositories

More open-source tools from NoLimitNodes:

- [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup): Install and run the Jito shredstream proxy on Linux
- [shredstream-proxy](https://github.com/no-limit-nodes/shredstream-proxy): Drop-in fork of jito-shredstream-proxy in Rust
- [Shred_Bench](https://github.com/no-limit-nodes/Shred_Bench): Compare raw Solana shred feeds on one host

See [all NoLimitNodes repositories](https://github.com/no-limit-nodes).

---

<p align="center">
  <b>Ready to move off Jito ShredStream?</b><br>
  Create a NoLimitNodes account at <a href="https://app.nolimitnodes.com/register"><b>app.nolimitnodes.com/register</b></a> and set up your shred destination.
</p>
