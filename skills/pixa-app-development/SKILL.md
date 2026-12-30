---
name: pixa-app-development
description: Use when building software on the Pixa blockchain - reading chain or social data, signing and broadcasting transactions with @pixagram/dpixa or another library, publishing artworks, minting and trading NFTs, computing votes and payouts, streaming blocks, or writing an indexer on PAF (Pixagram's HAF) or on Pixamind.
---

# Building on Pixa

Load `pixa-ecosystem` for the map, `pixa-hf31` for what changed on 2026-12-21, and `pixa-hf32` for what changes on
2026-12-31. Pixa speaks Hive's JSON-RPC,
so Hive knowledge transfers; this skill is the list of things that do not.

## Constants you need

| | Value |
|---|---|
| RPC | `https://api.pixagram.com` (failover: `https://pixarex.net`, `https://merlion.surf`, `https://blockforge.lol`, `https://boitata.quest`, `https://pixa-dubai.xyz`, `https://whaleapi.net`) |
| Chain ID | `706978616772616d` + `"0" × 48` (ASCII `pixagram`, zero-padded) |
| Key prefix | `PIX` |
| Assets | `"1.000 PIXA"`, `"1.000 PXS"`, `"1.000000 VESTS"`; NAI form `@@000000021` PIXA, `@@000000013` PXS, `@@000000037` VESTS |
| Request body limit | 1 MiB through the public API (nginx); transactions up to ~2 MiB on chain; `custom_json` ≤ 64 KiB |
| Testnet | none public. Do not use `Client.testnet()` (Hive's testnet ID) or `pixagram.dev`. |

## Choose a client

| You want | Use |
|---|---|
| JS/TS in Node ≥ 20.19 or the browser | **`@pixagram/dpixa`** (repo `pixaclient`). 1.7.0 or later for HF31 (NFTs, voting bar, Pixa field names), 1.10.0 for HF32 (conversion power, the two witness lists, operations 95 and 96). `npm view @pixagram/dpixa version` says which version is published. |
| Any language, read only | plain JSON-RPC over HTTPS |
| Another language, signing | a Hive library where you can set chain ID and prefix, **after** the digest test below |
| Offline keys | `cli_wallet -o` in `pixarex/pixacore:<version>` (`pixadock/pixagram:<version>` up to 1.30.1) |
| SQL over the whole chain | a PAF database (see `pixa-api-node`) |

Do not use `@hiveio/dhive` to sign transfers: it writes Hive's legacy symbol bytes and refuses `PIXA`.

## Read

```bash
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_accounts","params":[["pixagram"]],"id":1}'
```

```js
import { Client } from "@pixagram/dpixa/lite";          // no crypto: ~16 kB gzip
const client = new Client(["https://api.pixagram.com", "https://pixarex.net"]);
const props = await client.database.getDynamicGlobalProperties();
const [acct] = await client.database.getAccounts(["pixagram"]);
const posts = await client.pixamind.getRankedPosts({ sort: "trending", tag: "", limit: 20 });
for await (const op of client.blockchain.getOperations()) { /* stream */ }
```

Useful methods: `condenser_api.get_reward_fund("post")`, `get_current_median_history_price`,
`get_witness_schedule`, `get_chain_properties`, `get_transaction`, `get_ops_in_block`,
`block_api.get_block_range`, `database_api.get_hardfork_properties`, `rc_api.find_rc_accounts`.

**Social data** (`bridge.*`, `follow_api.*`, `tags_api.*`, social `condenser_api` calls) comes from the
indexer. Pixamind adds `pixamind_api` (`get_info`, `get_events`, `get_metrics`, from 1.1.0 also `get_account_restrictions` and `list_restrictions`), `pixamind_content`
(`get_content_metadata`, `get_post_history`), `pixamind_graph`, `pixamind_feed` (`get_promoted_posts`,
`get_promotions`) and `pixamind_nft`. Nodes deployed from `pixa-node-api` at 1.32.1 run Pixamind 1.1.0, at
1.31.1 Pixamind 1.0.0, and at 1.30.1 Hivemind 1.28.8, which has none of the `pixamind_*` namespaces. A node on 1.30.1 stopped
at hardfork 31, one on 1.31.1 stops at hardfork 32, and both then serve old data: check the `time` of the head block (`get_dynamic_global_properties`). Probe with `{"method":"pixamind_api.get_info"}` and fall back to `bridge.*`. Reference: `pixamind/docs/pixamind/API.md`.

**Field names.** Read both spellings: `pxs_balance`/`hbd_balance`, `percent_pxs`/`percent_hbd`,
`reward_pixa`/`reward_hive`, `total_vesting_fund_pixa`/`_hive`. Public 1.30.x nodes rename through the gateway,
a bare 1.30.x hived answers Hive's names, 1.31 answers Pixa's itself. dpixa 1.7.0 types declare both.

## Write

```js
import { Client, PrivateKey } from "@pixagram/dpixa";
const client = new Client("https://api.pixagram.com");
const posting = PrivateKey.fromString(process.env.POSTING_WIF);

await client.broadcast.vote({ voter: "alice", author: "bob", permlink: "art", weight: 10000 }, posting);
await client.broadcast.json({ id: "follow", required_auths: [], required_posting_auths: ["alice"],
  json: JSON.stringify(["follow", { follower: "alice", following: "bob", what: ["blog"] }]) }, posting);
const { id } = await client.broadcast.sendOperations([["claim_reward_balance", {
  account: "alice", reward_pixa: "0.000 PIXA", reward_pxs: "0.000 PXS", reward_vests: "1.000000 VESTS" }]], posting);
```

- `broadcast.*` returns when the node **accepts** the transaction; poll `condenser_api.get_transaction(id)` for
  the block.
- Keys: posting for social ops, active for money, witness ops, feeds and **every NFT action**. Keys stay on
  the client; never send a WIF to a server.
- Pass amounts as strings (`Asset.from("5.000 PIXA")`), never bare numbers.
- With dpixa ≤ 1.6.0, fields renamed to Pixa names (`percent_pxs`, `reward_pixa`, `pxs_amount`, witness
  props) were only understood through the public gateway; sending them to a bare pre-1.31 hived broke the
  signature. 1.7.0 writes both names; `witness_set_properties` keys are always `hbd_exchange_rate`,
  `hbd_interest_rate`.

**Digest test before trusting any library.** `condenser_api.get_transaction_hex` returns the chain's
serialization of an unsigned transaction; the digest is `sha256(chain_id || bytes_without_trailing_00)`.
Compare with your library's digest for every operation type you use (dpixa:
`cryptoUtils.transactionDigest(tx, chainId)`). Full script: wiki `09-developers/sdks-and-libraries.md`.

## Artworks

An artwork is a top-level `comment` whose `body` is exactly one `data:image/webp;base64,…` URI of a
**lossless WebP** (`VP8L`), nothing else; `json_metadata` with `"format": "image"`, `tags`, `app`, `license`;
`parent_permlink` = first tag, never a `portal-…` community. One root post per 5 minutes. Spec: wiki
`09-developers/artwork-encoding-spec.md`. When displaying one, validate it (image data URI, valid base64, magic
bytes matching the type, < 7,000,000 characters, < 40,000,000 pixels) and render with square pixels.

## Votes and payouts (from HF31)

- Full vote = 3% of the bar, refill 15%/day. Use `client.rc.getVoteCost(account, weight)` and `getVPMana`;
  they read `vote_power_reserve_rate` and `voting_mana_regeneration_seconds` from the chain.
- Pending payout of a post: `claim = c == 0 ? r : r × min(r + 3c/10, c) / c` with
  `c = get_reward_fund("post").author_reward_ceiling`, then `claim × reward_balance / recent_claims`. Or read the
  node's `pending_payout` (Pixamind stores it). Never `r × reward_balance / recent_claims` alone.
- Payouts under 0.020 PXS are zeroed. Curators get 40%.
- Promote a post: transfer PXS to `null` with memo `@author/permlink` (`client.broadcast.promote`).

## NFTs (from HF31)

```js
await client.nft.mint({ account: "alice", permlink: "my-artwork", editions: 5, royalty: 1000,
                        license: "All rights reserved" }, activeKey);        // fee 5.000 PXS, burned
await client.nft.offerReserve({ account: "alice", permlink: "my-artwork", price: "10.000 PXS" }, activeKey);
await client.nft.buyFromReserve({ account: "bob", author: "alice", permlink: "my-artwork" }, bobActive);
await client.nft.list({ account: "bob", nft: "@alice/my-artwork/1", price: "50.000 PXS" }, bobActive);
const nft = await client.nft.getNft("alice", "my-artwork");                 // reserve, reserve_price, ...
const page = await client.pixamind.getNft("alice", "my-artwork");          // market summary (Pixamind)
```

Rules: root post of the minter, never minted before; prices in PXS; royalty ≤ 25% fixed at mint; license ≤
72 KiB fixed at mint; `nft_buy` price must equal the ask; never-expiring offers read `1969-12-31T23:59:59`
(use `nftTime()`). Operation spec: `pixacore/doc/devs/operations/37_nft.md`; indexer: `pixamind/docs/pixamind/NFT.md`.

## Conversions and restricted accounts (from HF32)

- Hardfork 32 is set for 2026-12-31 12:00 UTC. Until `last_hardfork` in `database_api.get_hardfork_properties` is 32 the old
  rules hold, and a `convert` request that still waits at the hardfork is not paid in PIXA: its PXS come back on its normal date.
- From then on, read `conversion_power_limit` and `conversion_power_used` from `database_api.find_accounts` (`condenser_api`
  does not have them) before offering a conversion. A 1.32.1 node fills these fields earlier, while nothing is enforced yet.
  PXS -> PIXA uses twice its value. PIXA -> PXS is also refused at a debt ratio of
  15% or more, if it would reach 15%, or if the account's own PXP (lent out counts, borrowed does not) would not be worth
  more than the PXS it holds afterwards.
- A settled `convert` can use fewer PXS than requested: read `amount_in` of `fill_convert_request_operation`, and credit
  `convert_request_returned_operation` (95).
- `transfer_restricted` and `vote_restricted` in the same answer say that the witnesses restrict the account: its
  transfers and conversions, or its votes, will be refused. A post with beneficiaries is refused too for
  `transfer_restricted`: leave them out.
- When a vote restriction starts, the account's witness votes disappear without an operation of their own: delete them on
  `account_restriction_changed_operation` (96).

## Indexers and apps on PAF

- **PAF** (Pixagram's HAF; its SQL interface is HAF's, unchanged): apps create a context (`hive.app_create_context`), consume block ranges with
  `hive.app_next_iteration` (or `hive.app_next_block`), and keep state in their own schema; PAF rewinds it on micro-forks. Data in `hafd.*`;
  read through `hive.operations_view`, `hive.blocks_view`. Typed ops: `body::hafd.operation::hive.<op>`.
  Docs: `paf/README.md`, `paf/src/hive_fork_manager/Readme.md`, `paf/doc/pixa_node_1.31.0.md`,
  `paf/doc/pixa_node_1.32.1.md` (operations 95 and 96).
- JSON in `body_value` keeps whatever names the node wrote at sync time; `coalesce` both spellings.
- **Pixamind event outbox** (`pixamind_api.get_events`, cursor-paged, fork-safe, enable with
  `--pixamind-events`) is the simplest feed of social and NFT events for a service; event types in
  `pixamind/docs/pixamind/EVENTS.md`.
- Never key on surrogate ids (`post_id`, account ids) across nodes; use `author/permlink` and account names.

## Pitfalls

| Symptom | Cause |
|---|---|
| `Invalid asset symbol: PXS` | a Hive library parsing amounts |
| `missing required active authority` on an NFT action | signed with the posting key |
| Signature rejected though the digest test passed | a renamed field sent to a node that does not read that name (dpixa ≤ 1.6.0 to a bare hived) |
| `pending_payout_value` far above what is paid after HF31 | estimate without the reward curve |
| A PXS balance that ends up too low after a conversion | operation 95 ignored |
| Print rate shown as on or off, 20% hard-coded | pre-HF32 rules: use `pxs_print_rate` as a share, and `pxs_start_percent` / `pxs_stop_percent` |
| Vote costs computed with 2% / 5 days | hard-coded pre-HF31 values |
| `Account initminer does not have sufficient funds` creating accounts | use `claim_account` + `create_claimed_account` (RC) or pay the voted fee |
| 413 / connection closed on big posts | body over 1 MiB at the public gateway |
