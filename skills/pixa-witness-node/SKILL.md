---
name: pixa-witness-node
description: Use when setting up, registering, operating, monitoring or upgrading a Pixa witness (block producer) and its bigmac-feed price feed, including the move to release 1.32.1, which hardfork 32 (set for 2026-12-31 12:00 UTC) requires, and the two lists of accounts a witness can publish from it.
---

# Running a Pixa witness

A witness runs a hived that produces a block in its slot every round, publishes a price feed every hour, and
keeps up with releases. Load `pixa-hf32` for the hardfork of 2026-12-31. Sources: `pixa-node-witness/README.md`,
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
| **Block-signing key** (new, generated offline) | blocks; `witness_set_properties`, from HF32 with the two lists | `pixagram/config.ini` → `private-key` |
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

Without a `config.ini` in the datadir hived still follows the chain (the compose file names seeds, and the program has
`api.pixagram.com:2001` built in), but it has no witness and lacks the plugins the feed needs: always use the repo's file.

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

- **Version**: the latest release is **v1.6.0** (`pixarex/bigmac-feed:v1.6.0`, 2026-12-15; `:latest` follows
  it). The `pixa-node-witness` repo pins it since its pull request 9 (December 2026); it pinned v1.5.0 from
  2026-12-14 (commit `1ef85bc`) and v1.3.0 before. v1.6.0 differs from v1.5.0 only for a country without a
  price row and in how the server's country is detected. A stack that has not pulled since still runs the
  older feed: `git pull && docker compose up -d --no-deps bigmac-feed` moves it, and the node keeps running. Keep
  `--no-deps`: without it Compose also recreates the node when the pull brought a new version, and that node refuses the
  old state file until it has been replayed.
- PIXA is valued on **two markets** by default (`--pair`, since v1.5.0), never at the last trade:
  - `coinstore:PIXAUSDT`, at the **order-book fair value**: impact mid of a `--impact-size` 1000 PIXA order,
    held inside the spread; spread ≤ `--max-spread` 25%;
  - `pixamarkets:WPIXA:SWAP.HIVE`, the pool on Hive Engine as [pixa.markets](https://pixa.markets) reports it:
    the day's VWAP when at least `--impact-size` PIXA traded in 24 h, else the pool's spot price. It counts
    only while the WPIXA bridge is open and covered and the reading is under 15 minutes old; SWAP.HIVE is
    valued at Hive's median HIVE price.

  Both answer → their average. One fails → the other alone, and the log says why (`WARNING: no fair value: …`).
  `--pair=coinstore:PIXAUSDT` keeps to the order book, as up to v1.4.0.
- The Big Mac comes from `--bigmac-price "7.30 CHF"` > `--country DE` (or `EUZ`) > the server's IP country
  (ipinfo.io, then ipwho.is, then country.is), read from `latest.csv` in the `bigmac-feed` repo (falls back to
  the last fetched copy, then the copy built into the binary).
- A country or territory **without a row** gets an **estimate** since v1.6.0: the median of the rows of its
  UN M49 sub-region (at least three, else the wider region, the continent, the world), each converted into
  its own currency at the day's rate. It is computed once a day, logged as an estimate, and never written to
  the file: report the price you pay to replace it (issue form in the `bigmac-feed` repo). `--estimate=false`
  fails the round instead, as v1.4.0 and v1.5.0 do. It never falls back to the US.
- No market with a fair value, no FX rate, or a server whose country cannot be told → nothing is published
  that hour; the chain keeps your previous feed (7 days).

```bash
docker run --rm pixarex/bigmac-feed:v1.6.0 --dry-run --once --witness=your-account   # no key needed
# one line of the log, wrapped here:
# Big Mac in US = 6.22 USD (pick-up price as of 2026-09-30)
#   | PIXA = … USDT [coinstore PIXAUSDT: …]
#   | PIXA = … USD [pixa.markets WPIXA:SWAP.HIVE: …]
#   | median PIXA = … USD → 1 PXS = … PIXA
# Dry run: would publish 1.000 PXS = … PIXA for your-account
```

Keep local settings in `docker-compose.override.yml` (repeat the repo's three `command` lines, then yours).
An `image:` line there overrides the repo's pin: take it out unless you mean to hold a version.

```yaml
services:
  bigmac-feed:
    command: [--witness=${WITNESS_ACCOUNT}, --rpc=http://pixacore:7777, --interval=1h, --country=CH]
```

Then `docker compose up -d --no-deps bigmac-feed` (not `restart`, which keeps the old command). The feed publishes through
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

hived refuses a state file written by another version (`Inconsistency occurs. A new index is created` or
`Blockchain config from shared memory file mismatch`),
so a version change is a pull plus a one-off forced replay:

```bash
git pull &&                               # new image tag in docker-compose.yml
grep image: docker-compose.yml &&         # must show the new version
docker compose pull pixacore &&           # the old node keeps producing while the image downloads
docker compose down --remove-orphans &&   # stops the node (also under an earlier service name) and the feed
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore &&
docker compose up -d                      # the node and the feed
```

At the end `docker compose ps` has to show the node as `Up`. An interrupted replay (Ctrl+C, a lost SSH connection) leaves
it off or restarting: run the block again. Keep the `&&`: a line runs only if the one before it worked. So if the pull fails, the old node keeps producing and nothing
has changed. A node that was stopped without its new image starts again on the old one, without a replay, once the old tag is
back in `docker-compose.yml`, as long as the new version has never run on its data.

### Hardfork 32: set for 2026-12-31 12:00 UTC

1. Move to **1.32.1** (`pixarex/pixacore:1.32.1`) before that time, with the commands above. Until the hardfork a 1.32.1 node
   follows the old rules. The hardfork starts at the set time if 17 of the 21 scheduled witnesses run 1.32.1, otherwise as soon
   as the 17th does. A witness left on 1.31.1 stops there, and blocks from older versions are rejected from then on; the same
   commands bring it back. Going back to 1.31.1 is possible until the hardfork, with a replay, and not after it.
2. The replay is mandatory: 1.32.1 refuses the state file of 1.31.1. The replay reads the block log on your own disk. For 3.3 million blocks it took one minute on a server with 4 cores, and up to three on a busy one, so a witness misses one to three blocks.
3. Verify after your next block: `get_witness_by_account` shows `running_version` 1.32.1, `hardfork_version_vote` 1.32.0 (the
   hardfork itself has the version 1.32.0) and `hardfork_time_vote` 2026-12-31T12:00:00. `get_hardfork_properties.next_hardfork`
   is `1.32.0` as soon as 17 are ready. After the hardfork `current_hardfork_version` is `1.32.0`. A witness that upgrades only
   then keeps its last vote, such as 1.31.0: a node votes only for a hardfork that has not applied yet.
4. Keep the node up around 12:00 UTC on that day, with an NTP clock: with exactly 17 upgraded witnesses the hardfork waits for
   each one that is away.
5. After the hardfork the witness can publish its two lists ([`pixa-hf32`](../pixa-hf32/SKILL.md), section 3): in the app
   on its own witness page, with `@pixagram/dpixa` 1.10.0, or with `cli_wallet`. For the wallet append
   `wallet_bridge_api` to the `plugin` line of `pixagram/config.ini`, best together with the upgrade; later a restart is
   enough. A list sent before the hardfork has no effect. Read the list back from
   another node than the one that took it. Whom to list is the operator's decision: never add names on your own.

### Hardfork 31: 2026-12-21 12:00 UTC, applied

The record of that move. A node still on 1.30.x goes straight to 1.32.1 with the commands above; for it points 3 and 4 still
matter.

1. The release was **1.31.1** (1.31.0 has no Docker image; 1.31.1 is the same node with the build
   fixed). Running it was the vote (`hardfork_version_vote` 1.31.0, named by its first two numbers); the fork
   applied once the scheduled witnesses' quorum (`ceil(scheduled × 17/21)`, 17 of 21) ran it. A witness
   left on 1.30.x went dark.
2. 1.31 changed the state layout (new global property, NFT indexes, the reward-fund vote histogram): the
   forced replay above was mandatory. It took about a minute on two cores;
   in the repository's check a 1.30.1 node followed the head again as 1.31.1 34 seconds after the upgrade began.
3. **On 2026-12-12 the `pixa-node-witness` repo moved to `pixarex/pixacore:1.31.1`** (commit `c709729`), and the service
   was renamed `pixagram` → `pixacore` (container `witness_pixacore_container`). That is why the upgrade uses
   `docker compose down --remove-orphans`: after `git pull` the old service is no longer in the file, and
   without `--remove-orphans` the old container keeps running and holds port 2001. `config.ini`, `.env` and
   the block log stay in `pixagram/`.
4. **Check `docker-compose.override.yml` and scripts first.** `git pull` does not touch them. A feed override
   with `--rpc=http://pixagram:7777` must say `--rpc=http://pixacore:7777`, or the feed stops reaching the
   node; a section headed `pixagram:` must be headed `pixacore:`, or Compose stops with `service "pixagram"
   has neither an image nor a build context specified`.
5. A witness that moved in time showed `running_version` 1.31.1, `hardfork_version_vote` 1.31.0 and
   `hardfork_time_vote` 2026-12-21T12:00:00 in `get_witness_by_account`.
6. After the fork `get_hardfork_properties.current_hardfork_version` was `1.31.0`, and the log said `HARDFORK 31`.
   Nothing changed for the feed: `feed_publish` and `witness_set_properties` are untouched by HF31.

## Troubleshooting

| Log / symptom | Fix |
|---|---|
| `unable to parse private key` | `private-key =` present but empty: uncomment and fill both lines, or comment both |
| `Won't produce block because I don't have the private key` | `config.ini` key ≠ on-chain `signing_key`; fix one, restart |
| `Inconsistency occurs. A new index is created` (1.32.1 on a 1.31.1 state file) or `Blockchain config from shared memory file mismatch` | image version changed: forced replay |
| `Headblock and statefile are inconsistent` | replay (`HIVED_EXTRA_ARGS=--replay-blockchain`) |
| Registered but never scheduled | approval below 1% of all VESTS (HF30 floor) |
| Feed: `no row for XX in the price file, so XX (estimate: …) = … is an estimate` | v1.6.0, not an error: the feed publishes with its region's median. Report the price you pay, or set `--bigmac-price` |
| Feed: `no pick-up price for XX in the price file yet` | v1.4.0, v1.5.0 or `--estimate=false`: nothing is published. Set `--bigmac-price`, or move to v1.6.0 with `git pull && docker compose up -d --no-deps bigmac-feed`, and report your price |
| Feed: `cannot tell which country this server is in` | set `--country` or `--bigmac-price` |
| Feed: `WARNING: no fair value: coinstore PIXAUSDT: spread … is wider than --max-spread` (or `pixa.markets …`) | that market is left out this hour; from v1.5.0 the feed publishes from the other one |
| Feed: `no PIXA fair value from any of the … market(s)` | no market has a fair value this hour; nothing to do, the previous feed stands |
| Your neighbours miss blocks after your slot | your clock is slow: fix NTP |
