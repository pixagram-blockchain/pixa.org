---
name: pixa-architecture
description: Use to explain or reason about how the Pixa blockchain is put together - hived, witnesses, PAF (Pixagram's HAF), Pixamind, the gateway and clients; what is consensus and what is an index; where each kind of data lives; how reads and writes travel; and Pixa's economic design compared with Hive.
---

# Pixa architecture

Read `pixa-ecosystem` first for the repository map. This skill explains the running system.

## The layers

```
           consensus                                   index / service                          client
 ┌───────────────────────────┐   P2P :2001   ┌──────────────────────────────────┐
 │ witness node              │◄────────────► │ API node                         │
 │  hived + witness plugin   │               │  hived (chain API, 11 plugins)   │
 │  signing key in config.ini│               │  PAF = hived + sql_serializer ─► PostgreSQL (hafd.*, hive.*)
 │  bigmac-feed ─feed_publish┘               │                                  │      │
 └───────────────────────────┘               │  Pixamind sync ◄─────────────────┘      │ hivemind_app.*, pixamind.*
                                             │  Pixamind API (PostgREST or Rust) ◄─────┘
                                             │  gateway "Jussi" (OpenResty): routes by method
                                             │  Caddy: TLS                       │
                                             └───────────────────────────────────┘
                                                              ▲ HTTPS JSON-RPC
                                           pixagram.com, your app (@pixagram/dpixa), curl
```

| Part | Repo | Consensus? | Role |
|---|---|---|---|
| **hived** | `pixacore` | yes | Validates blocks, keeps state in `shared_memory.bin`, answers `database_api`, `condenser_api`, `block_api`, `account_history_api`, `rc_api`, `network_broadcast_api`, … |
| **Witness** | `pixacore` + `pixa-node-witness` | yes | A hived with the `witness` plugin and a block-signing key. Produces a block every 3 s when scheduled. |
| **Price feed** | `bigmac-feed` | its output is | Publishes `feed_publish` hourly; the chain's median feed prices PXS↔PIXA conversions and payouts. |
| **PAF** | `paf` | no | Pixagram's fork of HAF (the repository was `haf` until 2026-12-26). A second hived that pushes each block, transaction and operation into PostgreSQL and rewinds app tables on micro-forks. |
| **Pixamind** | `pixamind` | no | Reads PAF, builds social tables, answers `bridge.*`, `follow_api.*`, `tags_api.*`, Hivemind's `condenser_api` social methods, and `pixamind_*` namespaces. Runs on irreversible blocks only. |
| **Gateway (Jussi)** | `pixa-node-api` (`jussi/nginx.conf`) | no | Sends `bridge`, `follow_api`, `tags_api`, the social `condenser_api` calls and, from 1.31.1, the `pixamind_*` namespaces to the indexer (Pixamind; Hivemind up to 1.30.1), everything else to hived. It renames Hive field names to Pixa's (see below); from 1.31 the node writes Pixa's names itself and the tables stay so that clients see the same names. |
| **Clients** | `pixaclient`, any HTTP client | no | Build and sign transactions locally; keys never leave the client. |

Everything not marked consensus can be rebuilt from the block log. An app that reads blocks directly needs
none of it.

## Chain basics (inherited from Hive)

- **Blocks** every 3 s, produced in rounds by up to 21 scheduled witnesses (DPoS). Irreversible once a
  supermajority of scheduled witnesses builds on it.
- **Transactions** carry one or more operations, reference a recent block (`ref_block_num`,
  `ref_block_prefix`), an expiration, and signatures over `sha256(chain_id || serialized_tx)`.
- **Operations** are numbered (`vote` 0, `comment` 1, `transfer` 2, … `custom_json` 18, … `nft` 37 from HF31).
  **Virtual operations** (`author_reward`, `producer_reward`, `nft_sold` 93, `nft_royalty` 94; from HF32 `convert_request_returned` 95 and
  `account_restriction_changed` 96) are written
  by the chain, never signed.
- **Authorities**: owner, active, posting, memo. Posting signs social actions; active signs money and
  governance (including witness registration, feeds and every NFT action).
- **Resource Credits (RC)** instead of fees for most operations, recharging from stake. From HF31, RC is part
  of consensus (upstream Hive's HF29 feature, renumbered).

## What a node keeps

| Path (data dir) | Holds | Rebuildable |
|---|---|---|
| `blockchain/block_log*` | every block since genesis | download again over P2P |
| `blockchain/shared_memory.bin` | current state | replay from the block log |
| `blockchain/comments-rocksdb-storage` | paid-out posts moved out of state | replay |
| `blockchain/account-history-rocksdb-storage` | per-account op history (API nodes) | replay |
| `config.ini` | settings and, on a witness, the signing key | **no — back it up** |

hived stamps its version into `shared_memory.bin` and refuses a state file from another build
(`Blockchain config from shared memory file mismatch`). **Every version change needs a replay** (or a snapshot
made by the new version).

## How a read travels

1. `POST https://api.pixagram.com` with a JSON-RPC 2.0 body.
2. Caddy terminates TLS; the gateway reads the method name.
3. Social methods go to Pixamind/Hivemind; all others to hived.
4. The answer comes back unchanged (from 1.31.0 nodes) or with Hive field names renamed to Pixa's (1.30.x
   behind the gateway).

## How a write travels

1. Client reads the head block (`get_dynamic_global_properties`), builds a transaction, signs it locally.
2. `condenser_api.broadcast_transaction` (or `network_broadcast_api`). hived checks signatures, authorities and
   RC, then relays to peers.
3. The next scheduled witness includes it, usually within 3 s.
4. PAF writes the block to PostgreSQL; Pixamind indexes it once it is irreversible. Then it appears in
   `bridge.*` results.

## Where each kind of data lives

| Data | Where | On chain |
|---|---|---|
| Artworks (pixel art as `data:image/...;base64` in the post body), posts, votes, transfers | blocks | yes |
| Balances, keys, witness votes, proposals, NFT ownership and offers | hived state, derived from blocks | yes (derived) |
| Follows, mutes, reblogs, community roles | `custom_json` ops in blocks; Pixamind keeps their effect | ops yes, tables are an index |
| Feeds, rankings, notifications, NFT market summaries, post edit history | Pixamind tables | no, computed |
| NFT license text | the `nft_mint` operation in the block log; state keeps only its SHA-256 and length | yes |
| Blog images that are not artworks | Arweave via an upload service; the post links them | no |

## Field names: Hive's vs Pixa's

The code is Hive's, so the node inherited `hbd_balance`, `reward_hive`, `percent_hbd`, …

- **Up to 1.30.1** hived answers with Hive's names; the gateway on public nodes renames them in both
  directions (`hbd_balance` → `pxs_balance`, `dhf_interval_ledger` → `dpf_interval_ledger`, …). Talking to a
  bare hived you see Hive's names.
- **From pixacore 1.31.0** the node itself uses Pixa's names in JSON (`pxs_balance`, `percent_pxs`,
  `reward_pixa`, `pixa_amount`, …) and still **accepts** Hive's names on input (a field given under both
  names must hold the same value). Exceptions that keep Hive's names because they are signed data:
  `witness_set_properties` keys `hbd_interest_rate`, `hbd_exchange_rate`.
- Symbols on the wire never changed: `PIXA`, `PXS`, `VESTS` (NAIs `@@000000021`, `@@000000013`, `@@000000037`).
  Binary formats are unchanged, so a transaction signs to the same digest either way.
- PAF stores the JSON the node wrote at sync time: a database kept across the upgrade holds **both**
  spellings. Read with `coalesce(body_value->'pxs_payout', body_value->'hbd_payout')`.

## Economic design (what differs from Hive)

| Lever | Pixa |
|---|---|
| Genesis | 100 M VESTS staked (75 M `pixa.rex`, 25 M `pixa.team`, both restricted to VESTS transfers), 245,098.039 PXS in `pixa.omnibus`, 0 liquid PIXA |
| Inflation split | content 70% / DPF 15% / witnesses 15% / vesting 0% |
| Passive yield | none: PXS interest is hard-locked to 0, `vesting_reward_percent` = 0 |
| Curation | 40% of a post's payout, `convergent_square_root` |
| Author curve | `convergent_linear` until HF31; `capped_quadratic` with a moving ceiling from HF31 |
| PXS | valued at one Big Mac: each witness publishes how many PIXA one local Big Mac costs; conversions use the median of 84 hourly samples |
| Debt limits | until HF32 new PXS stop at a debt ratio of 20% and proposals are paid in full; from HF32 the PXS part of author rewards and proposal pay fall from 10% and end at 15%, and PIXA -> PXS conversions are refused from 15%. Haircut above 30% |
| Conversion limits | none until HF32; from it 5% of an account's PXP a week out of PXS, 10% into it |
| Restricting an account | not possible until HF32; from it 17 of the 21 counting witnesses can stop an account's transfers or votes, through public lists |
| Witness scheduling | since HF30 a witness needs approval from ≥ 1% of all VESTS; hardfork quorum is `ceil(scheduled × 17/21)` |
| Account creation | fee voted by witnesses (20.000 PIXA in Oct 2026) or claimed accounts paid with RC |
| Promoted posts | burn PXS to `null` with memo `@author/permlink` (Pixamind feature) |
| NFTs | native from HF31, priced in PXS, mint fee 1.000 PXS per copy, burned |

Every figure with its source line in the code: wiki `21-reference/chain-parameters.md` (check the HF31 rows
against `pixa-hf31`).
