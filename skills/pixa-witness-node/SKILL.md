---
name: pixa-witness-node
description: Use when setting up, registering, operating, monitoring or upgrading a Pixa witness (block producer) and its bigmac-feed price feed, including the move to release 1.31.1 before hardfork 31 on 2026-12-21 12:00 UTC.
---

# Running a Pixa witness

A witness runs a hived that produces a block in its slot every round, publishes a price feed every hour, and
keeps up with releases. Load `pixa-hf31` for the hardfork in December 2026. Sources: `witness/README.md`,
wiki `10-node-operators/become-a-witness.md` and `run-a-node.md`, [pixa.org/witness.html](https://pixa.org/witness.html),
`bigmac-feed/README.md`.

## What it takes

| | |
|---|---|
| Server | 2 vCPU / 4 GB RAM / 50 GB SSD, x86-64 (4 / 8 / 100 for headroom). Witness-only uses ~1–1.5 GB RAM. Pick a provider and region other witnesses do not use. |
| Network | TCP **2001** open to the world (P2P). Port 7777 stays inside the compose network: a witness serves no public API. |
| Clock | NTP-synchronised, offset **< 50 ms**. A slow clock makes the *next* witness miss its block (one witness 2.672 s slow caused 121 of 123 collisions). Measure from the server with an NTP probe, not `date` over SSH. |
| Stake | none to register, but since HF30 a witness is **scheduled only with approval from ≥ 1% of all VESTS**. |
| Commitment | never miss blocks (`total_missed` is public and permanent), feed every hour (feeds older than 7 days stop counting), upgrade before each hardfork. |

## Two keys, never mixed

| Key | Signs | Lives in |
|---|---|---|
| **Block-signing key** (new, generated offline) | blocks; `witness_set_properties` | `pixagram/config.ini` → `private-key` |
| **Active key** of the account | `witness_update` (registration), `feed_publish` | `.env` → `WITNESS_WIF` for the feed |

Owner key never goes on a server. `chmod 600` both files; never commit them.

## Setup

```bash
# 1. signing key, offline
docker run --rm -it --entrypoint /home/hived/bin/cli_wallet pixarex/pixacore:<version> -o
#    new >>> suggest_brain_key        → keep brain_priv_key, wif_priv_key, pub_key (PIX…)

# 2. the stack: pixacore (hived, 4 plugins) + bigmac-feed; the data directory is still pixagram/
git clone https://github.com/pixagram-blockchain/pixa-node-witness.git && cd pixa-node-witness
nano pixagram/config.ini      # uncomment and fill: witness = "your-account" / private-key = 5…
chmod 600 pixagram/config.ini && git update-index --skip-worktree pixagram/config.ini
nano .env                     # WITNESS_ACCOUNT=your-account / WITNESS_WIF=<active key>
chmod 600 .env

# 3. node first; wait for "entering live mode", then one "Got … transactions on block …" every 3 s
docker compose up -d pixacore && docker compose logs -f pixacore
```

The shipped `config.ini` loads `witness database_api condenser_api network_broadcast_api`, seeds from
`api.pixagram.com:2001`, and listens on 7777 only for the feed. **Never add** `enable-stale-production = true`
or `required-participation = 0` (genesis-node settings that disable split protection). A bare
`private-key =` crash-loops with `unable to parse private key`.

Without a `config.ini` in the datadir hived starts isolated (no seed, no witness): always use the repo's file.

## Register (`witness_update`, active key)

```js
const { Client, PrivateKey } = require("@pixagram/dpixa");
const client = new Client(["https://api.pixagram.com"]);
await client.broadcast.sendOperations([["witness_update", {
  owner: "your-account",
  url: "https://pixagram.com/@your-account/witness",   // non-empty: who runs it, where, how to reach you
  block_signing_key: "PIX…",                            // pub_key from step 1
  props: { account_creation_fee: "20.000 PIXA", maximum_block_size: 2097152, hbd_interest_rate: 0 },
  fee: "0.000 PIXA",
}]], PrivateKey.fromString(process.env.ACTIVE_WIF));
```

- `hbd_interest_rate` must be 0 (PXS interest is locked). dpixa 1.7.0 accepts `pxs_interest_rate` and writes
  both names; older versions only work for this through the public gateway.
- Since HF30: a brand-new registration with the null key is refused; accounts with open authorities (`temp`,
  `null`) cannot register or publish feeds.
- Re-run the same operation to change URL, key or votes. To go offline cleanly, set the signing key to the
  null key `PIX1111111111111111111111111111111114T1Anm` (allowed for an existing witness unless it is the last
  enabled one).
- Votes in `props`: account creation fee (median of scheduled witnesses; floor 0.001 PIXA), block size
  (131072 – 2097152; everyone voted 2097152). Other parameters: `pixacore/doc/witness_parameters.md`.

## The price feed (`bigmac-feed`)

Each witness states how many PIXA one **local Big Mac (pick-up price)** costs; the chain takes the median of
the scheduled witnesses hourly, conversions use the median of the last 84 samples.

- PIXA is valued at the **order-book fair value** (impact mid of a `--impact-size` 1000 PIXA order, held inside
  the spread; spread ≤ `--max-spread` 25%) on `coinstore:PIXAUSDT` by default, never the last trade.
- The Big Mac comes from `--bigmac-price "7.30 CHF"` > `--country DE` (or `EUZ`) > the server's IP country,
  read from `latest.csv` in the `bigmac-feed` repo (falls back to the last fetched copy, then the copy built
  into the binary). A country without a row **fails the round**; it never falls back to the US.
- No fair value or no FX rate → nothing is published that hour; the chain keeps your previous feed (7 days).
- **Version**: current release is **v1.4.0** (`pixarex/bigmac-feed:v1.4.0`, 2026-11-20: own price file,
  per-country euro rows, no US fallback). The `pixa-node-witness` repo still pins v1.3.0 (as of 2026-12-11). Dry-run
  before switching; if your country has no row, set `--bigmac-price` and report a price (issue form in the
  `bigmac-feed` repo).

```bash
docker run --rm pixarex/bigmac-feed:v1.4.0 --dry-run --once --witness=your-account   # no key needed
```

Keep local settings in `docker-compose.override.yml` (repeat the repo's three `command` lines, then yours):

```yaml
services:
  bigmac-feed:
    image: pixarex/bigmac-feed:v1.4.0
    command: [--witness=${WITNESS_ACCOUNT}, --rpc=http://pixacore:7777, --interval=1h, --country=CH]
```

Then `docker compose up -d bigmac-feed` (not `restart`, which keeps the old command). The feed publishes through
your own node over the compose network; the key never leaves the machine.

## Operate

| Check | How |
|---|---|
| Producing | log `Generated block #N …`; `Won't produce block because I don't have the private key for PIX…` = key mismatch |
| Missed blocks, version | `condenser_api.get_witness_by_account` → `total_missed` flat, `running_version` = majority, `hardfork_version_vote` |
| Scheduled | `condenser_api.get_witness_schedule` → `current_shuffled_witnesses` |
| Feed age | the [witness status page](https://pixagram.com/witness-status/) |
| Automated | cron: `npx github:pixagram-blockchain/witness-status#<pinned commit> --check` (exit 0 ok, 1 warn, 2 critical, 3 fetch failed), from a machine without keys |

- Restart right after your own block: `docker compose restart pixacore`. (Up to 1.30.1 the service was
  `pixagram` and the image `pixadock/pixagram`; a node that has not upgraded still has those names.)
- Long maintenance: a **standby node with its own signing key**; switch by re-running `witness_update` with
  its public key. Never run two nodes signing with the same key.
- Back up `config.ini`, `.env` and the brain key. The chain can be re-downloaded; keys cannot.

## Upgrade (every release needs a replay)

hived refuses a state file written by another version (`Blockchain config from shared memory file mismatch`),
so a version change is a pull plus a one-off forced replay:

```bash
git pull                                  # new image tag in docker-compose.yml
docker compose pull pixacore              # the old node keeps producing while the image downloads
docker compose down --remove-orphans      # stops the node (also under an earlier service name) and the feed
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore
docker compose up -d                      # the node and the feed
```

If the pull fails, stop: the old node is still producing and nothing has changed.

### Hardfork 31: before 2026-12-21 12:00 UTC

1. Move to **1.31.1** before the deadline (1.31.0 has no Docker image; 1.31.1 is the same node with the build
   fixed). Running it is your vote (`hardfork_version_vote` 1.31.0, named by its first two numbers); the fork
   applies at the first block at or after that time once the scheduled witnesses' quorum
   (`ceil(scheduled × 17/21)`, 17 of 21) runs it. After activation, blocks from older versions are rejected: a witness
   left on 1.30.x goes dark.
2. 1.31 changes the state layout (new global property, NFT indexes, the reward-fund vote histogram): the
   forced replay above is mandatory, or load a snapshot made by 1.31. It takes about a minute on two cores;
   in the repository's check a 1.30.1 node followed the head again as 1.31.1 34 seconds after the upgrade began.
3. **Since 2026-12-12 the `pixa-node-witness` repo pins `pixarex/pixacore:1.31.1`** (commit `c709729`), and the service
   is renamed `pixagram` → `pixacore` (container `witness_pixacore_container`). That is why the upgrade uses
   `docker compose down --remove-orphans`: after `git pull` the old service is no longer in the file, and
   without `--remove-orphans` the old container keeps running and holds port 2001. `config.ini`, `.env` and
   the block log stay in `pixagram/`.
4. **Check `docker-compose.override.yml` and scripts first.** `git pull` does not touch them. A feed override
   with `--rpc=http://pixagram:7777` must say `--rpc=http://pixacore:7777`, or the feed stops reaching the
   node; a section headed `pixagram:` must be headed `pixacore:`, or Compose stops with `service "pixagram"
   has neither an image nor a build context specified`.
5. Verify after the replay: `condenser_api.get_version` → `blockchain_version` 1.31.1; after your next block
   `get_witness_by_account` shows `running_version` 1.31.1, `hardfork_version_vote` 1.31.0,
   `hardfork_time_vote` 2026-12-21T12:00:00.
6. After the fork: `get_hardfork_properties.current_hardfork_version` = `1.31.0`, log `HARDFORK 31`.
   Nothing changes for the feed: `feed_publish` and `witness_set_properties` are untouched by HF31.

## Troubleshooting

| Log / symptom | Fix |
|---|---|
| `unable to parse private key` | `private-key =` present but empty: uncomment and fill both lines, or comment both |
| `Won't produce block because I don't have the private key` | `config.ini` key ≠ on-chain `signing_key`; fix one, restart |
| `Blockchain config from shared memory file mismatch` | image version changed: forced replay |
| `Headblock and statefile are inconsistent` | replay (`HIVED_EXTRA_ARGS=--replay-blockchain`) |
| Registered but never scheduled | approval below 1% of all VESTS (HF30 floor) |
| Feed: `no pick-up price for XX in the price file yet` or `cannot tell which country this server is in` | set `--country` or `--bigmac-price`, and report your price |
| Feed: `no PIXA fair value from any of the … market(s)` | thin book; nothing to do, the previous feed stands |
| Your neighbours miss blocks after your slot | your clock is slow: fix NTP |
