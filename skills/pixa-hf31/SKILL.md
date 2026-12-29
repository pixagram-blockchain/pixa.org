---
name: pixa-hf31
description: Use for anything that hardfork 31 (release 1.31.1, mainnet 2026-12-21 12:00 UTC) changes on the Pixa blockchain - native NFTs (operation 37), the 3% voting bar, the capped_quadratic author reward curve, Pixa field names in node JSON, upstream Hive HF29 features - and what developers, indexers and witnesses must do about it.
---

# Hardfork 31

| | |
|---|---|
| Release | pixacore **1.31.1** (`HIVE_BLOCKCHAIN_VERSION`), `HIVE_NUM_HARDFORKS` = 31. 1.31.0 (2026-12-10) is the same node, but its full build, the one the Docker image makes, did not compile: it has binaries and no image. 1.31.1 (2026-12-12) fixes the build; both vote for hardfork `1.31.0`. |
| Mainnet time | **Monday 2026-12-21 12:00:00 UTC** (`HIVE_HARDFORK_1_31_TIME = 1797854400`) |
| Activation | in force since block 3107583, the first block at or after that time for which the scheduled witnesses ran 1.31 and voted for it (quorum `ceil(scheduled × 17/21)`: 17 of 21). A 1.30.1 node stopped at that block. |
| Source of truth | `pixacore/libraries/protocol/hardfork.d/1_31.hf`, `pixacore/doc/hf31-nft-and-voting-bar.md`, `pixacore/doc/hf31-reward-curve.md`, `pixacore/doc/devs/operations/37_nft.md` |
| Previous | HF29 2026-09-18 block 402205 (reward fund reset, scaled quorum); HF30 2026-10-07 block 949330 (1% approval floor, security and economic fixes); 1.30.1 2026-10-15 (no hardfork, upstream 1.28.8) |

**Naming history.** Until 1.31.0 the Pixa features were drafted as a separate "hardfork 32" (release 1.32.0).
They were folded into HF31 before anything was scheduled. A text from before 2026-12-10 that says HF32 — including the PDF
*"Pixa hardfork 32 explanation and justification"* and its curve `√r × (1 + (r/c)³)` — is a superseded draft of this
hardfork. The number now belongs to a different one, release 1.32.1: see `pixa-hf32`.
The shipped curve is the one below. A testnet that applied the old HF31 or HF32 must be restarted.

**The release has moved on.** The rules below are in force, but 1.31.1 is not the release to stay on: it stops at
hardfork 32, set for 2026-12-31 12:00 UTC. Release 1.32.1 carries these rules too.

Upstream Hive's own hardfork 29 is in HF31 too, renumbered: Pixa had already used 29 and 30, so upstream code
that says `HIVE_HARDFORK_1_29_<feature>` is `HIVE_HARDFORK_1_31_<feature>` here.

## 1. Native NFTs — `nft_operation` (37)

A **root post** is minted by its author into 1–10,000 copies. One operation, five actions, **active** authority.

| Action | Actor | Effect |
|---|---|---|
| `nft_mint` | author | `editions` 1–10,000, `royalty` 0–2500 bp (≤ 25%), `license` UTF-8 ≤ 72 KiB, `fee` = editions × **1.000 PXS**, burned. The post can no longer be edited or deleted. |
| `nft_list` | owner | fixed price in **PXS** (PIXA refused), optional `expiration`. Edition 0 = the author offers the whole **reserve** (untouched copies) at one price. |
| `nft_unlist` | owner | withdraw the offer (edition 0: the reserve offer) |
| `nft_buy` | buyer | `price` must equal the asking price. Royalty `price × royalty / 10000` (rounded down to 0.001) to the author unless the author sells; rest to the seller. Edition 0 buys the lowest-numbered reserve copy, all of the price to the author. |
| `nft_transfer` | owner | gift, no payment, no royalty; to `null` burns the copy. Not for edition 0; not to the treasury or restricted accounts. |

- Ids: `@author/permlink/0` is the NFT, `@author/permlink/N` copy N.
- Virtual ops: `nft_sold_operation` (93), `nft_royalty_operation` (94).
- Op 37 was `reset_account_operation`, a placeholder no block ever held.
- Read state: `database_api.get_nft_params`, `find_nfts`, `list_nfts`, `list_nft_editions`. Market pages,
  history, license text: Pixamind `pixamind_nft.*` (`get_nfts`, `list_editions`, `list_created`, `list_owned`,
  `list_market`, `get_history`, `get_license`). Client: `client.nft.*` in `@pixagram/dpixa` 1.7.0.
- **Never-expiring offers**: omit `expiration`. The node stores 2106-02-07T06:28:15 but writes JSON times in
  32 signed bits, so it **reads back as `1969-12-31T23:59:59`**. Treat any time before 1970 as that time + 2³²
  seconds. The node refuses input times after 2038-01-19T03:14:07.

## 2. The voting bar

| | Until HF31 | From HF31 |
|---|---|---|
| 100% vote costs | 2% of the bar (`vote_power_reserve_rate` 10) | **3%** (rate 5) |
| Refill, voting and downvote bars | 432,000 s = 5 days, 20%/day | **576,000 s = 6 d 16 h, 15%/day** |
| Delegation return | 5 days | **7 days** (604,800 s) |
| Dust threshold, downvote pool, RC refill | — | unchanged |

- New global property **`voting_mana_regeneration_seconds`**, returned by `get_dynamic_global_properties`
  (`database_api` and `condenser_api`). Read it and `vote_power_reserve_rate`; never hard-code 2% or 5 days.
- Vote cost: `ceil(floor(effective_vests × |weight| × 86400 / 10000) / (vote_power_reserve_rate × voting_mana_regeneration_seconds))`.
- At the fork block every bar is first settled at the old rate, then the new values apply. Delegations removed
  before the fork keep their return date.
- Consequence: the dust threshold stays 50,000 rshares, but each full vote spends 1.5× the mana, so the
  smallest stake whose full vote counts drops from 2.5 to about 1.67 Pixa Power (derived from the formula
  above, not stated in the source docs).

## 3. The author reward curve: `capped_quadratic`

With `r` = net rshares of the post and `c` = `author_reward_ceiling`:

```
claim  = c == 0 ? r : r * min(r + 3c/10, c) / c          (integers, rounded down)
payout = claim * reward_balance / recent_claims           (PIXA, then split at the feed price)
```

- A vote on the smallest post is worth 30% of a vote at the ceiling (floor); from 70% of `c` on every vote
  counts in full.
- `c` = 290% of the "level", the post size above which half of the last 15 days of votes sit (a 256-bucket
  histogram of rshares, weighted by rshares; one post counts for at most 4 levels). Recomputed every block.
- Curation is unchanged: 40%, `convergent_square_root`, `content_constant` 2,500.
- API: `get_reward_fund` / `get_reward_funds` add `author_reward_ceiling` (string, `"0"` before the fork) and
  `author_reward_curve` reads `capped_quadratic`.
- **Pending-payout estimates of the form `rshares × reward_balance / recent_claims` become wrong** (up to 3.3×
  too high for small posts). Apply the curve, or use the node's `pending_payout` from
  `effective_comment_vote_operation`, which Pixamind stores as-is.
- At the fork block: the first ceiling is read from pending posts, the curve is switched, and `recent_claims`
  is converted so the fund keeps paying what it receives.
- Reference implementation: `pixacore/doc/devs/reward_ceiling_reference.py`; C++ in
  `libraries/chain/util/reward.cpp` and `reward_ceiling.cpp`.

## 4. Upstream Hive HF29 features (renumbered to 31)

RC is part of consensus; the authority size limit is enforced on account recovery; limit orders with a
nonexistent asset are refused; the last execution of a recurrent transfer can be modified; every proposal id
is validated on removal.

## 5. Pixa names in node JSON (release 1.31.0, not fork-gated)

The 1.31.0 node writes `pxs_balance`, `percent_pxs`, `reward_pixa`, `pixa_amount`, `total_vesting_fund_pixa`,
… itself, and still accepts Hive's names on input (both together only if equal). `witness_set_properties`
keys `hbd_interest_rate` / `hbd_exchange_rate` keep Hive's names (signed data). Aliases kept:
`database_api.list/find_hbd_conversion_requests`, cli_wallet `convert_hbd`, `convert_hive_with_collateral`,
`estimate_hive_collateral`. Wire symbols and signing digests are unchanged.

## Checklists

**App and front-end developers**
- [ ] Upgrade to `@pixagram/dpixa` 1.7.0 or later (NFTs, voting bar maths, field names), and to 1.10.0 for hardfork 32.
- [ ] Read refill time and vote cost from the chain (`client.rc.getVoteCost`, `getVPMana`).
- [ ] Apply the capped_quadratic curve to any payout estimate you compute yourself.
- [ ] Accept both `hbd_*` and `pxs_*` field spellings when reading history.
- [ ] Show minted posts as non-editable (`nft_minted: true` on every Pixamind post object).

**Indexers and apps on PAF** (Pixagram's HAF)
- [ ] Run PAF at 1.32.1 (`pixarex/paf:1.32.1`; for 1.31.1 it was `pixarex/haf:1.31.1`); on a database kept from before
      1.31 run the extension update (`operation_types_update.sql`) so op types 37, 93, 94 exist.
- [ ] `coalesce` both JSON spellings; typed columns (`hive.*_operation`) keep their names.
- [ ] Handle never-expiring NFT offers (`1969-12-31T23:59:59`).

**Witnesses** (see `pixa-witness-node`)
- [ ] Run 1.32.1. A node still on 1.30.1 goes straight to it; the release for hardfork 31 was 1.31.1. Blocks from versions
      before 1.31 are rejected, and from hardfork 32 on the ones from 1.31 too.
- [ ] The upgrade changes the state layout: replay (`--force-replay`).
- [ ] The node's service is renamed `pixagram` → `pixacore`: stop the old one with
      `docker compose down --remove-orphans`, and fix override files and scripts that name it.

**API node operators** (see `pixa-api-node`)
- [ ] Move hived, PAF and the indexer together to `pixarex/pixacore:1.32.1`, `pixarex/paf:1.32.1`,
      `pixarex/pixamind:1.1.0`; PAF and Pixamind sync again (about a quarter of an hour). For hardfork 31 the images were
      `pixarex/pixacore:1.31.1`, `pixarex/haf:1.31.1` and `pixarex/pixamind:1.0.0`.
- [ ] Services are renamed after their repositories: `pixacore`, `paf`, `pixamind_setup`, `pixamind_sync`,
      `pixamind`. The second was `haf` at 1.31.1 and became `paf` after its repository, renamed on 2026-12-26.

## Release state to verify (as of 2026-12-12)

Released on 2026-12-12: pixacore `v1.31.1`, paf `v1.31.1` (the repository was `haf` then), pixamind `v1.0.0`; the images
`pixarex/pixacore:1.31.1`, `pixarex/haf:1.31.1`, `pixarex/pixamind:1.0.0` on Docker Hub (the images are named
after their repositories; up to 1.30.1 they were `pixadock/pixagram`, `pixadock/pixagram-haf`,
`pixadock/hivemind`); `@pixagram/dpixa` 1.7.0 on npm (2026-12-11); the `pixa-node-witness` and `pixa-node-api`
repositories pinned 1.31.1. **Not yet on that day:** all 21 scheduled witnesses and the public API nodes still
ran 1.30.1, and the app had no screen that mints or buys. Check before you assume otherwise:

```bash
curl -s 'https://hub.docker.com/v2/repositories/pixarex/pixacore/tags?page_size=5' | jq -r '.results[].name'
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_witness_schedule","params":[],"id":1}' | jq '.result | {majority_version, hardfork_required_witnesses}'
npm view @pixagram/dpixa version
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"database_api.get_hardfork_properties","params":{},"id":1}'
```

After activation `current_hardfork_version` was `1.31.0` and `processed_hardforks` had 32 entries (from hardfork 32 on:
`1.32.0` and 33), nodes logged `HARDFORK 31`, and `get_reward_fund("post").author_reward_curve` is `capped_quadratic`.
