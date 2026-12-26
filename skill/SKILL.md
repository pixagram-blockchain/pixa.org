---
name: pixagram
description: Use when interacting with the Pixagram blockchain — a Hive fork. Triggers on tasks that mention Pixagram, PIXA / PXS / VESTS tokens, the api.pixagram.com endpoint, the node (pixacore), PAF (this fork's HAF) or the Pixamind indexer, hardfork 31 and its native NFTs, or any account/post/witness operation on this chain. Tells the agent which endpoint to hit, which token names to use, which fields/accounts are renamed, the genesis allocations, voting and reward rules that differ from upstream Hive, and that the standard Hive API surface applies for everything else.
---

# Pixagram

A fork of [Hive](https://hive.io), tracking upstream **hived 1.28.8**. The chain is on hardfork 30, active since 2026-10-07 12:00 UTC at block 949330 (see [Hardfork 30](#hardfork-30--witness-approval-floor-security-and-economic-fixes)). Release **1.31.1** (2026-12-12) carries **hardfork 31**, dated **2026-12-21 12:00 UTC**: native NFTs, a new voting bar and a new author reward curve (see [Hardfork 31](#hardfork-31--native-nfts-the-voting-bar-the-author-reward-curve)). On 2026-12-12 every scheduled witness and the public nodes still ran 1.30.1, so check what a node runs (`condenser_api.get_version`, `database_api.get_hardfork_properties`) before relying on anything hardfork 31 adds. The standard Hive RPC surface (`condenser_api.*`, `database_api.*`, `bridge.*`, `follow_api.*`, `tags_api.*`) works — only the renames and tuning below differ.

## Endpoints

| Node | RPC | Location |
|---|---|---|
| Primary | https://api.pixagram.com | Warsaw |
| | https://merlion.surf | Singapore |
| | https://blockforge.lol | France |
| | https://pixarex.net | Iowa, US |
| | https://pixa-dubai.xyz | Dubai |
| | https://boitata.quest | São Paulo |

Use `https://api.pixagram.com` unless you have a reason not to. The others are
independent full nodes on the same chain and answer identically — each runs the
full stack, so `bridge.*` and `network_broadcast_api` work on all of them.

There is no testnet endpoint. `pixagram.dev` appears in older documentation and
was the built-in `--rpc` default of `bigmac-feed` before v1.1.0 (from v1.1.0 it is
`https://api.pixagram.com`); it no longer serves an API and now resolves to GitHub
Pages. Pass the RPC endpoint explicitly anyway.

All of these serve full Hive-compatible JSON-RPC. `bridge.*`, `follow_api.*`, `tags_api.*` and select `condenser_api.*` social methods are routed to the social indexer behind the same endpoint: **Pixamind** 1.0.0 on a node at 1.31.1, Hivemind 1.28.8 on a node still at 1.30.1. Pixamind answers Hivemind's methods with the same parameters and results and adds the `pixamind_*` namespaces ([Hardfork 31](#hardfork-31--native-nfts-the-voting-bar-the-author-reward-curve)).

## Docker images

Use the published images when a local Pixagram node, PAF node, social indexer, or witness feed is needed. From release 1.31.1 they are on Docker Hub under `pixarex`, each named after its repository:

| Image | Use |
|---|---|
| `pixarex/pixacore:1.31.1` | Main blockchain node (`hived`) and CLI wallet — the release for hardfork 31 |
| `pixarex/haf:1.31.1` | PAF node (`hived` + PostgreSQL 17 indexer). PAF is Pixagram's fork of HAF; its repository was `haf` until 2026-12-26 and is `paf` since, and its images after 1.31.1 are `pixarex/paf`. Inside, the names are HAF's (`haf_block_log`, `haf_admin`) |
| `pixarex/pixamind:1.0.0` | Pixamind setup, sync, and social and NFT API server; takes Hivemind's place (needs PAF 1.31.1) |
| `pixarex/bigmac-feed:v1.6.0` | Witness price feed publisher — the latest release, 2026-12-15 |

`bigmac-feed` has its own version numbers and its own releases: [`pixagram-blockchain/bigmac-feed`](https://github.com/pixagram-blockchain/bigmac-feed), whose README holds the flags and the rules. What a feed does depends on its version, and witnesses do not all run the same one: check the image tag of a stack before describing its feed (`pixa-node-witness` pins v1.6.0 since December 2026; a stack that has not pulled since still runs v1.5.0 or v1.3.0).

| Since | The feed |
|---|---|
| v1.3.0 (2026-10-30) | values PIXA at the order book's fair value, never the last trade, and prices the Big Mac in its own currency: no currency is privileged |
| v1.4.0 (2026-11-20) | reads the Big Mac's pick-up price per country from Pixa's own file, `latest.csv` in its repository ([pixa.org/bigmac.html](https://pixa.org/bigmac.html)), not from The Economist's index |
| v1.5.0 (2026-12-14) | values PIXA on two markets, Coinstore's PIXA/USDT order book and the WPIXA / SWAP.HIVE pool on [Pixa Markets](https://pixa.markets): their average, or the one that answers when the other gives no fair value |
| v1.6.0 (2026-12-15) | runs in any country or territory: one with no row in `latest.csv` gets an estimate in its own currency, the median of the rows of its region, where v1.4.0 and v1.5.0 published nothing |

Up to 1.30.1 the images were `pixadock/pixagram:1.30.1`, `pixadock/pixagram-haf:1.30.1` and `pixadock/hivemind:1.28.8`. A node that has not been upgraded still runs them; they stop at hardfork 31.

Tag history under `pixadock`: `:pre-mainnet` is the old alphanet build (pre-1.28.7 tree, `hived_admin` entrypoint), `:mainnet` there is the 1.28.7 build the chain launched on and later followed the releases up to 1.30.1, `:1.29.0` ran from the hardfork 29 rollout on 2026-09-16, `:1.30.0` ran from hardfork 30, and `:1.30.1` is the last release published there. The Hivemind build that ran with HAF 1.30.0 is kept as `pixadock/hivemind:1.28.6`. Under `pixarex`, `:mainnet` follows the current release (1.31.1 and `pixamind:1.0.0` since 2026-12-12). Pin the version tag anyway.

There are two ready-made deployments, and which one you want depends on whether
you intend to produce blocks:

| Repo | What it runs | Use it for |
|---|---|---|
| [`pixagram-blockchain/pixa-node-api`](https://github.com/pixagram-blockchain/pixa-node-api) | `pixacore`, `paf`, Pixamind setup/sync/server, Jussi, Caddy TLS | A public API node. No witness, no feed. |
| [`pixagram-blockchain/pixa-node-witness`](https://github.com/pixagram-blockchain/pixa-node-witness) | `pixacore` plus `bigmac-feed`, two containers | Block production only. No PAF, no PostgreSQL, no public API. |

The two repositories were named `pixagram-node` and `witness` until December 2026, and
GitHub redirects those names. Up to 1.30.1 their services were `pixagram`,
`pixagram_haf` and `hivemind_setup` / `hivemind_sync` / `hivemind`; from 1.31.1 they are
`pixacore`, `haf` and `pixamind_setup` / `pixamind_sync` / `pixamind`, and `haf` has since
become `paf`, after its repository, with its container, `paf_container`. The data
directories keep their names, `pixagram/` and `pixagram-haf/`. An operator keeps the
directory of an existing clone under the name it has: Compose names the network after
it, and on an API node the volumes that hold the TLS certificate.

`pixagram-blockchain/alphanet` is the original development stack these were split
out of, and still pins the 1.30.1 images; use one of the two above for a new deployment.

An API node wants roughly 4 vCPU / 16 GB. Below about 24 GB of RAM you **must**
lower PostgreSQL's `shared_buffers` — PAF ships it at 16 GiB, tuned for full
Hive, and Postgres refuses to start if it cannot reserve that. Drop a file into
`pixagram-haf/haf_postgresql_conf.d/` (it is bind-mounted and read last):

```
shared_buffers = 1536MB
effective_cache_size = 3GB
maintenance_work_mem = 384MB
```

The main image includes `/home/hived/bin/cli_wallet`. Override the entrypoint to run it; it defaults to the Pixagram chain ID. Use `-o` for offline signing, or pass `--server-rpc-endpoint=ws://...` for a websocket RPC node.

```bash
mkdir -p wallet
docker run --rm -it \
  --user "$(id -u):$(id -g)" \
  -v "$PWD/wallet:/wallet" \
  -w /wallet \
  --entrypoint /home/hived/bin/cli_wallet \
  pixarex/pixacore:1.31.1 \
  -o
```

Minimal direct node example:

```bash
mkdir -p pixagram
sudo chown 1000:1000 pixagram      # the image's hived user; changes nothing if that is your own uid
docker run --rm -it \
  -p 7777:7777 -p 2001:2001 \
  -v "$PWD/pixagram:/home/hived/datadir" \
  -e DATADIR=/home/hived/datadir \
  -e SHM_DIR=/home/hived/datadir/blockchain \
  -e HTTP_PORT=7777 \
  -e HIVED_UID=1000 \
  --ulimit nofile=1048576:1048576 \
  --entrypoint /bin/bash \
  pixarex/pixacore:1.31.1 \
  -lc 'exec /home/hived/docker_entrypoint.sh /home/hived/bin/hived'
```

**Both examples write into a directory of the host, so the user matters.** The wallet runs as your own user (`--user`), or it cannot save `wallet.json`. The node runs as the image's `hived` user, uid 1000, and has to own its data directory: hence the `chown`, which the two setups do in their `init_permissions` container. Without it, a host whose user has another uid gets `mkdir: Permission denied` and the container stops. `HIVED_UID` does not replace the `chown`: the entrypoint then changes the uid of `hived` in the image, but the process that is already running keeps uid 1000.

**Entrypoint path differs by image generation.** Images built from the pre-1.28.7 tree run the build and the daemon as `hived_admin`, so the entrypoint is `/home/hived_admin/docker_entrypoint.sh`. From hived 1.28.7 onward (`:mainnet`, `:1.29.0`, `:1.30.0`, `:1.30.1`, and `pixarex/pixacore:1.31.1`) everything runs as `hived` and the entrypoint is **`/home/hived/docker_entrypoint.sh`** (as above). Check with `docker inspect --format '{{.Config.Entrypoint}}' <image>` rather than assuming.

Without a `pixagram/config.ini` in the bind-mounted datadir, hived starts in **isolation** — no `p2p-seed-node`, no witness, no plugins beyond defaults. For a turnkey witness-only setup that joins the live network out of the box, use the [`pixagram-blockchain/pixa-node-witness`](https://github.com/pixagram-blockchain/pixa-node-witness) repo (docker-compose + minimal `config.ini` pre-wired to `api.pixagram.com:2001`).

## Differences from Hive

### Tokens & addresses
| | |
|---|---|
| Liquid native | **PIXA** (replaces HIVE) |
| Second token | **PXS**, Pixa Supra (replaces HBD). It promises no price: do not call it stable or pegged |
| Staked | **VESTS** (same as Hive), shown to users as Pixa Power (PXP) |
| Public-key prefix | **`PIX`** (e.g. `PIX6LLegb…`) |
| Chain ID | derived from ASCII string `"pixagram"` (padded to 32 bytes) |

When building legacy-format asset payloads, send `PIXA` / `PXS` as the on-wire symbol bytes (not `STEEM` / `SBD` that older Hive clients hardcode). HF26 NAI-format assets work as-is.

### Size limits
| | Upstream Hive | Pixagram |
|---|---|---|
| Transaction size, as hived enforces it (`maximum_block_size − 256` bytes) | ~64 KiB (witnesses vote 65,536) | **~2 MiB** (witnesses vote 2,097,152, the hard cap) |
| `custom_json` payload (`HIVE_CUSTOM_OP_DATA_MAX_LENGTH`) | 8 KiB | **64 KiB** |
| JSON-RPC request body at `api.pixagram.com` | — | **1 MiB** (nginx default in front of Jussi) |

`HIVE_MAX_TRANSACTION_SIZE` is raised to 128 KiB, but no consensus code checks a transaction against it: it only sets `HIVE_MIN_BLOCK_SIZE_LIMIT`, the smallest block size witnesses may vote. The real ceiling is the voted block size. Posts carry their images as base64 data URIs, so one post can run to hundreds of kilobytes (the largest on chain is about 498 kB). Anything over 1 MiB is rejected by the public API before it reaches the chain.

### API field renames
Jussi rewrites these in responses (and accepts the new names in requests):

| Hive | Pixagram |
|---|---|
| `hbd_balance` | `pxs_balance` |
| `hbd_exchange_rate` | `pxs_exchange_rate` |
| `hbd_interest_rate` | `pxs_interest_rate` |
| `reward_hive` / `reward_hbd` | `reward_pixa` / `reward_pxs` |
| `total_vesting_fund_hive` | `total_vesting_fund_pixa` |
| `current_hbd_supply` | `current_pxs_supply` |
| `dhf_interval_ledger` | `dpf_interval_ledger` |

Symbols inside response strings (`"1.000 HBD"` etc.) are also normalized to PIXA/PXS.

From release 1.31 the node itself writes 16 operation fields under Pixa's names and still reads Hive's on input: `percent_pxs`, `reward_pixa` / `reward_pxs`, `pxs_amount` / `pixa_amount` (escrow), `pxs_payout` / `pixa_payout` (`author_reward`, `comment_benefactor_reward`), `pxs_interest_rate` (`witness_update`), `pixa_vested`, and the fields of the conversion and hardfork virtual operations. Read both spellings: account history written before the upgrade, and nodes still on 1.30.1, carry Hive's. The keys `hbd_interest_rate` and `hbd_exchange_rate` inside `witness_set_properties` are signed data and keep their names. In `cli_wallet`, `convert_pxs`, `convert_pixa_with_collateral` and `estimate_pixa_collateral` are the commands; Hive's names remain as aliases.

### Governance
- **DPF** (Decentralized Pixa Fund) replaces Hive's DHF. Same mechanics — funded by `proposal_fund_percent = 15%` of per-block inflation.
- Treasury account is **`pixa.omnibus`** (replaces `steem.dao` / `hive.fund`). Holds PXS only; spendable only via approved DPF proposals.

### Reward curves (tuned)
| | Value | Note |
|---|---|---|
| `author_reward_curve` | `convergent_linear` until hardfork 31, then **`capped_quadratic`** | Hive's until hardfork 31; Pixa's own from it (see [Hardfork 31](#hardfork-31--native-nfts-the-voting-bar-the-author-reward-curve)) |
| `curation_reward_curve` | `convergent_square_root` | same as Hive post-HF21 |
| `content_constant` (`s`) | **`2500`** | **drastically smaller** than upstream's `2_000_000_000_000` — tuned for pre-mainnet rshare scale so small accounts produce non-zero rshares |
| `percent_curation_rewards` | `40%` | of the content reward pool |

### Price feed quorum
Upstream requires `HIVE_MIN_FEEDS` (= `HIVE_MAX_WITNESSES / 3` = 7) published feeds before a median exists. Pixagram lowers this to `max(1, num_scheduled_witnesses / 3)`, so the median tracks published feeds even while the chain runs on a handful of witnesses. Combined with the genesis feed seed (below), conversions and treasury accounting work from block 1.

**`get_config` is misleading here.** It still reports `HIVE_MIN_FEEDS: 7`, because
only the runtime check was lowered, not the macro it echoes. Do not read that
value as the effective quorum. The observable proof is that the median tracked
live feeds while the chain was running on six witnesses, and reported the feed
price rather than the seeded genesis value.

### Hardfork 31 — native NFTs, the voting bar, the author reward curve

Dated **2026-12-21 12:00:00 UTC** (`HIVE_HARDFORK_1_31_TIME = 1797854400`), with hived **1.31.1** (`pixacore` tag `v1.31.1`; 1.31.0 has binaries and no image). It applies at the first block at or after that time for which 17 of the 21 scheduled, producing witnesses run 1.31; with fewer it waits for the seventeenth. Until then a 1.31.1 node follows today's rules, so nodes upgrade ahead of it. A node left on 1.30.1 stops at the hardfork block. Until release 1.31.0 these changes were drafted as "hardfork 32": there is no hardfork 32.

**Is it in force?** `database_api.get_hardfork_properties.last_hardfork` is 30 before and 31 after; `condenser_api.get_witness_schedule` gives `majority_version` and `hardfork_required_witnesses`. Do not describe anything below as live on a chain that still answers 30.

**NFTs, in the protocol.** One operation, `nft_operation` (id 37), mints, offers, buys, gives and burns; virtual operations `nft_sold` (93) and `nft_royalty` (94) record a sale. No contract, no second chain, no escrow.
- The author of a root post mints it in 1 to 10,000 numbered copies (editions) for **1.000 PXS per copy, burned**, and sets a royalty of 0 to 25% and the licence text (at most 73,728 bytes; the state keeps its SHA-256). Neither can change, and a minted post can no longer be edited or deleted.
- Prices are fixed and in PXS; there are no auctions and no bids. On a sale the author receives the royalty (rounded down to 0.001 PXS) unless the author is the seller, and the seller the rest.
- Copies that never left the author and carry no offer of their own are the reserve, addressed as copy 0: the author offers it at one price and each buyer gets its lowest-numbered copy.
- A copy can be given without payment; given to `null` it is burned.
- An offer with no end date reads `1969-12-31T23:59:59` in the node's JSON; Pixamind's methods return real dates and leave the field out.
- An NFT is named `@author/permlink/N`, with `N` = 0 for the NFT itself. Read from the node with `database_api.get_nft_params`, `find_nfts`, `list_nfts`, `list_nft_editions`; from the indexer with `pixamind_nft.get_nfts`, `list_editions`, `list_created`, `list_owned`, `list_market`, `get_history`, `get_license`. `cli_wallet` has no NFT commands; `@pixagram/dpixa` 1.7.0 has them under `client.nft`.

**The voting bar.** A full-strength vote spends 3% of the full mana bar (it was 2%) and the bar refills 15% a day (it was 20%): `vote_power_reserve_rate` goes from 10 to 5 and `voting_mana_regeneration_seconds` from 432,000 to 576,000. The same stake sustains 5 full votes a day instead of about 10, each with 1.5 times the rshares. Delegations return after 7 days instead of 5. Downvote mana, the vote dust threshold and the 5-day Resource Credit recharge are unchanged. Read the values from `get_dynamic_global_properties`, never hard-code them: `vote_power_reserve_rate` and `delegation_return_period` are there on every node; `voting_mana_regeneration_seconds` only on a 1.31 node, so take 432,000 where it is absent.

**Author rewards.** The curve becomes `capped_quadratic`: a vote is worth more the more votes its post has, from a floor of 30% of a full vote up to a ceiling above which every vote counts in full. With `c` = `author_reward_ceiling` from `get_reward_fund("post")`, a post's claim is `rshares × min(rshares + 3c/10, c) / c` in whole numbers, and `rshares` while `c` is 0. The ceiling follows the votes of the last 15 days. So `rshares × reward_balance / recent_claims` is right only for a post at the ceiling and up to 3.3 times too high for a small one; `pending_payout_value` from the API already applies the curve. Curation is unchanged (40%, `convergent_square_root`).

**From upstream Hive's hardfork 29,** which 1.30.1 carried without activating: a recurrent transfer with one execution left can be modified; the authority size limit also holds in account recovery; a limit order naming a nonexistent asset is refused; Resource Credits are consensus; every proposal id is validated on removal.

**Pixamind 1.0.0** takes Hivemind's place on API nodes from 1.31.1: same methods, schemas and roles, plus `pixamind_api` (`get_info`, `get_metrics`, `get_events`), `pixamind_content`, `pixamind_graph`, `pixamind_feed` and `pixamind_nft`. Every post gains `nft_minted` and `promoted`. A node still on Hivemind answers `pixamind_api.get_info` with "Could not find API".

**Upgrading**, in the directory of the setup:

```bash
# witness (pixa-node-witness)
git pull
docker compose pull pixacore
docker compose down --remove-orphans     # stops the node under its old service name too
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore
docker compose up -d

# API node (pixa-node-api): the same, with `docker compose pull` for every image, and before `up`:
sudo rm -rf pixagram-haf/haf_db_store pixagram-haf/blockchain pixagram-haf/logs pixagram-haf/p2p
```

The witness is away for about two minutes; an API node serves the social API again after about a quarter of an hour, PAF and Pixamind having synced from scratch. A `docker-compose.override.yml`, script or monitor that names the service `pixagram` has to say `pixacore`.

### 1.30.1 "Bastion Anchor" — upstream 1.28.8, no hardfork

Released **2026-10-15**. Consensus was unchanged: the chain stayed on hardfork 30, and `get_hardfork_properties.current_hardfork_version` stayed `1.30.0`. Nodes report `blockchain_version 1.30.1`, and 1.30.0 and 1.30.1 nodes interoperate. The release brings upstream Hive, HAF and Hivemind 1.28.8:

- `account_history_rocksdb` no longer keeps every RocksDB file open. 1.30.0 leaked about 14,000 file descriptors a day.
- p2p recovers on its own from stalled chain threads and bursts of false "invalid block" verdicts. A slightly early block is held until its slot.
- `author_reward_operation.curators_vesting_payout` reports the curation actually paid, so a few historical values differ from 1.30.0 by one to three VESTS units.
- `get_dynamic_global_properties` no longer returns `total_reward_fund_hive` and `total_reward_shares2`. Both have been zero since HF17.
- Hivemind 1.28.8 needs HAF 1.30.1. It adds pending author and curation reward endpoints, computed with Pixagram's 40% curation share and `pixa.omnibus` as the treasury.
- Upstream's own hardfork 29 is compiled in as **HF31** (`HIVE_HARDFORK_1_31_*`) and cannot activate under 1.30.1; release 1.31 schedules it as part of [hardfork 31](#hardfork-31--native-nfts-the-voting-bar-the-author-reward-curve). It covers RC as consensus, the authority size limit in account recovery, nonexistent assets in limit orders, modifying the last recurrent transfer, and validating every proposal id on removal.

Upgrading needs `--force-replay`. API nodes also wipe HAF and resync HAF and Hivemind together. PostgreSQL stays at 17.

### Hardfork 30 — witness approval floor, security and economic fixes

Activated **2026-10-07 12:00:00 UTC** at **block 949330** (`HIVE_HARDFORK_1_30_TIME = 1791374400`) with hived **1.30.0**; all nine witnesses voted for it against a scaled quorum of eight.

**Live from 1.30.0, not hardfork-gated:**
- The schedule assertion counts only *enabled* witnesses, so a null-key registration can no longer stop schedule updates and halt the chain.
- The hardfork-vote quorum counts only witnesses that produced within the last two rounds, so idle registrations cannot raise it out of reach.
- A transaction may carry at most 1,000 signatures (`PIXA_MAX_TRANSACTION_SIGNATURES`), checked before key recovery on both the API and p2p paths. Node-local policy, not consensus.

**From activation:**
- **Approval floor.** A witness needs approval of at least 1 % of outstanding VESTS to be scheduled. If no enabled witness meets it, scheduling falls back to every enabled witness, so the schedule never collapses.
- **Open authorities barred.** Accounts whose active authority is satisfiable without a signature (`temp`, `null`) cannot run `witness_update`, `witness_set_properties` or `feed_publish`.
- **Null signing key.** Rejected for a brand-new registration and for disabling the last enabled witness. An existing witness *can* still take itself offline with the null key `PIX1111111111111111111111111111111114T1Anm`, and since this release that removes it from the schedule cleanly.
- **Owner history** is recorded from activation, so account recovery works for owner changes made afterwards.
- **Vote dust** is `PIXA_HF30_VOTE_DUST_THRESHOLD = 50,000` rshares, so a full vote counts from 2.5 VESTS instead of 2,500.
- **Witness pay.** While fewer than 21 witnesses are scheduled each block pays exactly the nominal share; it had been weighted by 21 / scheduled, issuing ~11.7 % a year instead of 9.75 %. `producer_reward` dropped from ~0.329 to ~0.141 VESTS per block.
- **DPF funding and proposal pay** carry the sub-0.001 PXS remainder (`util::dhf_funding_without_truncation`) instead of truncating every block, so the fund receives its full 15 % share; it had received about 74 % of it. The hourly `dhf_funding` is the place to see it.
- **Reward conversion** no longer burns the PIXA that does not fit a whole 0.001 PXS.
- **`custom_json` / `custom`** resource credits are priced in proportion to payload length.

**Verifying:** `get_hardfork_properties.current_hardfork_version` is `1.30.0` and `processed_hardforks` has 31 entries; every node logs `HARDFORK 30 at block 949330`.

### Hardfork 29 — reward denominator reset and witness-scaled hardfork quorum

Activated **2026-09-18 12:00:00 UTC** at **block 402205** (`HIVE_HARDFORK_1_29_TIME = 1789732800`) with hived **1.29.0**.

**Why it exists.** Mainnet genesis (2026-09-04) applied HF1–28 at block 1, and HF17/19/21 each seed the post reward fund's `recent_claims` with a Steem/Hive-mainnet snapshot (guarded only by `#ifndef IS_TEST_NET`). The fund therefore started at 5.036e17 — roughly 1.2 million times this chain's real claim scale — so every author payout before HF29 came out below `HIVE_MIN_PAYOUT_HBD` (0.020 PXS) and was **zeroed** by `util::get_rshare_reward()`, with the rshares consumed anyway. Symptom: `pending_payout_value` of 0.00x and no `author_reward_operation` even on well-voted posts.

**What `apply_hardfork(29)` does:**
- Sets the `post` fund's `recent_claims` to `min(current, PIXA_HF29_RECENT_CLAIMS)`, with `PIXA_HF29_RECENT_CLAIMS = 27,500,000,000,000` (2.75e13 = `max(15 d × daily claims, 99 × largest pending claim)` measured on 2026-09-13; the second term binds, i.e. no single post can take more than 1 % of the pool at activation). Never raises the value; balances, VESTS, PXS, the treasury and feeds are untouched.
- From then on `recent_claims` converges to its steady state (~15 d × daily claims) within about two months regardless of the seed, and the first post cashing out after activation pays real PXS — at launch-time activity tens of PXS per average post, thinning as more people post.
- Hardfork quorum: upstream requires `HIVE_HARDFORK_REQUIRED_WITNESSES = 17` scheduled witnesses, which assumes a full 21-slot schedule and can never be reached on a small chain. Pixagram uses `pixa_hardfork_quorum(n) = clamp(ceil(n × 17 / 21), 1, n)` over the witnesses actually scheduled — 8 → 7, 21 → 17. The hardfork-vote tally uses it from 1.29.0 onward (it has to: it is what gates HF29); the majority-version tally and the API-visible `witness_schedule.hardfork_required_witnesses` switch at activation (17 → 7 with 8 scheduled) and are refreshed on every schedule update. Votes for a hardfork version at or below the current one are ignored — witnesses created after genesis carry a default `0.0.0` vote that upstream's block producer could never replace while `last_hardfork == HIVE_NUM_HARDFORKS`.

**Operational facts.** After activation a block from a witness still below 1.29.0 is rejected (`witness.running_version >= current_hardfork_version`). Moving a node across hived versions needs a replay, not a restart: hived stamps its `get_config` into `shared_memory.bin` and refuses a state file written by another version (`Blockchain config from shared memory file mismatch`), and HAF cannot replay into a Postgres that already holds blocks. The working recipe — one-off `--force-replay --exit-before-sync` for the consensus node, HAF and the social indexer resynced from scratch and started together — is in the READMEs of `pixa-node-api` and `pixa-node-witness`.

**Verifying at T:** `condenser_api.get_reward_fund("post").recent_claims` drops to `27500000000000`; `get_hardfork_properties.last_hardfork` becomes 29 (`processed_hardforks` gains its 30th entry); `get_witness_schedule.hardfork_required_witnesses` becomes 7; every node logs `HARDFORK 29`. Do reward math from hived, not from the social API: Hivemind reports `rshares` / `net_rshares` ×10⁶ relative to the consensus values in `effective_comment_vote_operation`. Pixamind 1.0.0 corrects those old votes when it syncs.

### Monetary policy — zero passive yield by design
Pixagram welds both of Hive's passive-yield levers to zero in consensus code, so **neither liquid PXS nor staked VESTS earns anything for merely being held**:

| Lever | Upstream Hive | Pixagram |
|---|---|---|
| `hbd_interest_rate` (PXS interest) | witness-median, `0`–`100%` | **hard-locked to `0`** — witnesses *cannot* publish a nonzero value (validation asserts `== 0`); the median is forced to 0. Changeable only by hardfork. |
| `vesting_reward_percent` (VESTS appreciation) | `15%` of inflation → vesting fund | **`0`** — the vesting fund gets no inflation top-up, so the VESTS:PIXA ratio stays ~flat. |

The HF21 inflation split is retuned to match: **content `70%` / DPF `15%` / witness `15%` / vesting `0%`** (upstream: `65` / `10` / `10` / `15`). The only reward flowing to stakers is **curation** (`40%` of the content pool, above) — payment for *active voting*, not passive yield on the stake.

### Communities (the social indexer)
Community names must match **`portal-[123]\d{4,6}`** (e.g. `portal-100001`) — Pixagram **kept upstream's `portal-` prefix**, did NOT rename to `pixagram-`. Fresh chain → no communities exist until `community_create` ops are broadcast.

## Init / system accounts & genesis allocations

| Account | Genesis allocation | Notes |
|---|---|---|
| `initminer` | 0 PIXA, 0 PXS, 0 VESTS at block 0 — accumulates VESTS via producer rewards | Sole witness at genesis; retired from block production on 2026-10-08. Mainnet schedules 21 elected witnesses (2026-12-12) |
| `pixa.rex` | **75,000,000 VESTS** | Sales pool of the token generation event (Pixa Rex S.A., Panama). **Not** `pixa.ico` — that name never shipped. Restricted account, see below. |
| `pixa.team` | **25,000,000 VESTS** | Team & advisors. Restricted account, see below. |
| `pixa.omnibus` (treasury) | **245,098.039 PXS** | DPF treasury — the PXS value of 25M PIXA at the genesis median feed (25,000,000 / 102). This is the figure at block 0; the balance grows every hour from DPF funding. Liquid PXS only, no VESTS: HF21 fires at block 1 and calls `lock_account()` on the treasury, which would strand any VESTS, and the proposal payout pipeline draws exclusively from the PXS balance. |
| `miners`, `null`, `temp`, `steem` | none | Hive-inherited system placeholders; empty key_auths → unspendable. `steem` is a keyless placeholder that exists only so the legacy pre-HF11 `recovery_account` lookup resolves; on Pixagram that fallback actually points at `initminer`. |

`pixa.rex` and `pixa.team` are each guarded by a **3-of-3 multisig** on all three authorities (owner, active, posting) — three independent signers, `weight_threshold = 3`, so all three signatures are required. The memo key is a single (non-consensus) key per account. The treasury `pixa.omnibus` is deliberately **keyless**.

Account creation was free at genesis (`account_creation_fee = 0`), but on the
live chain the witness-schedule median is now **20.000 PIXA**, the fee the
witnesses publish. It can never return to zero: `HIVE_MIN_ACCOUNT_CREATION_FEE`
is 1 (0.001 PIXA), so the moment any witness published chain properties via
`witness_set_properties_operation` the median left zero for good. Read the
current value from `condenser_api.get_chain_properties`.

That matters more than it looks, because **`initminer` holds no liquid PIXA** — its
genesis allocation is 0 PIXA and it only ever accrues VESTS from producer rewards.
A plain `account_create` from initminer therefore fails with:

```
Account initminer does not have sufficient funds for balance adjustment
```

Create accounts through the **subsidy pool** instead, which spends RC rather than
PIXA. In `cli_wallet`:

```
claim_account_creation   <creator> "0.000 PIXA" true
create_claimed_account   <creator> <new_account> <owner_key> <active_key> <posting_key> <memo_key> "{}" true
```

The pool is funded per block by `account_subsidy_budget` (decaying at
`account_subsidy_decay`); both are visible in `condenser_api.get_chain_properties`
alongside the current `account_creation_fee`.

### Restricted accounts: `pixa.rex` and `pixa.team`

Both are welded shut in consensus code — they exist to hold and distribute stake, nothing else. The **only** value-moving operation either can perform is a **direct VESTS transfer** (`transfer_operation` with a VESTS amount), which upstream Hive forbids entirely; Pixagram special-cases it so the stake moves straight into the recipient's `vesting_shares` (subject to delayed-voting rules) instead of requiring a power-down.

Everything else is rejected with `"This account is restricted to VESTS transfers only."`:

| Blocked | Operations |
|---|---|
| Liquid movement | `transfer` (non-VESTS), `transfer_to_vesting`, `transfer_to_savings`, `transfer_from_savings` |
| Stake mechanics | `withdraw_vesting` (power down), `delegate_vesting_shares`, `claim_reward_balance` |
| Social | `comment`, `vote` |
| Governance | `account_witness_vote`, `account_witness_proxy` |
| Custom | `custom`, `custom_json`, `custom_binary` (checked against every required-auth set) |

The guard runs at two levels: per-evaluator, and a blanket check in `apply_operation` that inspects each operation's required authorities — so an operation is blocked whenever one of these accounts appears in *any* auth set, not merely as the nominal sender.

**Allowed exception:** `account_update` / `account_update2`, so the signers can rotate keys and metadata.

### Initial supply summary (block 0)
| | |
|---|---|
| Liquid PIXA | **0** — no liquid PIXA at genesis; everything flows from inflation / powerdowns |
| Vested PIXA (in `total_vesting_fund_pixa`) | **100,000,000 PIXA** backing 100M VESTS |
| Total VESTS | **100,000,000** (75M `pixa.rex` + 25M `pixa.team`) |
| Liquid PXS | **245,098.039** (in `pixa.omnibus`) |
| **VESTS : PIXA at genesis** | **1 : 1** in display units (= 1,000,000 raw microVESTS per display PIXA). Macro: `HIVE_INITIAL_VESTING_PRICE = VEST_price(1000, 1)`. Diverges from Hive/Steem's historical `1 STEEM ≈ 0.0018 VESTS` genesis ratio. |
| **Genesis median feed** | `1 PXS = 102 PIXA` seeded in source so conversions work before witnesses publish. Witnesses now publish their own readings with `bigmac-feed` (latest release v1.6.0, see [Docker images](#docker-images)): the pick-up price of a Big Mac in the witness's country, in that country's currency, divided by PIXA's fair value on the markets, instead of a fixed reference price. The feeds differ by design and the value moves, so never assume one. On 2026-11-03 the 21 feeds ranged from 31.731 to 70.792 PIXA per PXS, seven still held the old placeholder, and the median was 51.000; on 2026-12-16 they ranged from 51.000 to 2,221.474 and `get_current_median_history_price` returned 1,121.857. Read it from that method. The median in force lags: it is the median of up to 84 hourly samples, so it tracks a change over hours rather than immediately. |

Unlike upstream Hive, the VESTS:PIXA ratio stays ~flat over time: Pixagram sets `vesting_reward_percent = 0`, so no inflation is added to `total_vesting_fund_pixa` without also issuing VESTS. All vesting-fund growth comes from power-ups and reward payouts that mint VESTS at the prevailing ratio (ratio-preserving). There is no passive staking yield — see [Monetary policy](#monetary-policy--zero-passive-yield-by-design) above.

## Quick examples

```bash
# Global chain state
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_dynamic_global_properties","params":[],"id":1}'

# Account (note: pxs_balance not hbd_balance)
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_accounts","params":[["initminer"]],"id":1}'

# Treasury balance (DPF)
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_accounts","params":[["pixa.omnibus"]],"id":1}'

# Reward fund (curves, constants, balance)
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_reward_fund","params":["post"],"id":1}'

# Median price feed
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_current_median_history_price","params":[],"id":1}'

# Social feed (the social indexer)
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"bridge.get_ranked_posts","params":{"sort":"trending","tag":"","limit":20},"id":1}'

# Which hardfork is in force (last_hardfork: 30, or 31 once hardfork 31 applies)
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"database_api.get_hardfork_properties","params":{},"id":1}'

# NFTs on sale — only on a node that runs Pixamind (1.31.1)
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"pixamind_nft.list_market","params":{"sort":"recent","limit":10},"id":1}'
```

For anything else on the chain's own rules, read the wiki at [pixa.org/wiki](https://pixa.org/wiki/) ([Hardfork 31](https://pixa.org/wiki/governance/hardfork-31.html), [NFTs and Marketplace](https://pixa.org/wiki/marketplace/nfts-and-marketplace.html)); for what did not change, the [Hive developer docs](https://developers.hive.io/) — methods and ops are identical.
