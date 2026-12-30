---
name: pixa-ecosystem
description: Use first for any task about the Pixa blockchain (Pixagram) to learn which repository does what, how they depend on each other, where each piece of documentation lives, and which other pixa-* skill to load next.
---

# Pixa ecosystem: the map

Pixa is the blockchain behind [pixagram.com](https://pixagram.com), a social network for pixel art. It is a fork of
[Hive](https://hive.io) (itself a fork of Steem): same JSON-RPC surface, same operations, with Pixa's tokens,
names and economic rules. Everything is open source under the GitHub organisation
[`pixagram-blockchain`](https://github.com/pixagram-blockchain).

State of the network on 2026-12-29: mainnet since 2026-09-04, hardfork 31 active since 2026-12-21 (block 3107583)
— see the `pixa-hf31` skill. **Hardfork 32 is set for 2026-12-31 12:00 UTC with release 1.32.1**, which every node needs by then
— see the `pixa-hf32` skill. Re-check versions before you act: they move.

## The repositories and how they relate

```
                       ┌──────────────────── pixacore (hived, cli_wallet) ───────────────────┐
                       │  consensus: every node runs it                                       │
                       ▼                                                                      ▼
   witness node:  hived + witness plugin  ◄── bigmac-feed (hourly PXS price feed)    API node: hived
                                                                                     + paf (hived + PostgreSQL)
                                                                                           │
                                                                                           ▼
                                                                                     pixamind (social indexer + JSON-RPC)
                                                                                           │
   apps ◄── pixaclient (@pixagram/dpixa, JS/TS) ◄── JSON-RPC over HTTPS ◄── gateway (Jussi) ┘

   information (Markdown docs) ──► pixa.org/wiki (built by the pixa.org repo)
```

| Repository | What it is | Language | Depends on | Upstream |
|---|---|---|---|---|
| [`pixacore`](https://github.com/pixagram-blockchain/pixacore) | The node: `hived` (consensus, state, chain APIs) and `cli_wallet`. Every rule of the chain lives here. Image `pixarex/pixacore:<version>` (`pixadock/pixagram` up to 1.30.1). | C++17, CMake | — | Hive `hived` 1.28.8 |
| [`paf`](https://github.com/pixagram-blockchain/paf) | PAF, the Pixa Application Framework: Pixagram's fork of HAF, the Hive Application Framework. A hived with the `sql_serializer` plugin that writes every block into PostgreSQL, plus the `hive_fork_manager` extension that lets apps consume blocks fork-safely. The repository was `haf` until 2026-12-26; nothing inside is renamed (database `haf_block_log`, role `haf_admin`, schemas `hive` and `hafd`), so an app written for HAF runs unchanged. Image `pixarex/paf:<version>`, from 1.32.1 (`pixarex/haf:1.31.1` before, `pixadock/pixagram-haf` up to 1.30.1). | C++, SQL | `pixacore` as the `hive` submodule (`../pixacore.git`) | Hive HAF 1.28.8 |
| [`pafah`](https://github.com/pixagram-blockchain/pafah) | PAFAH, PAF Account History: Pixagram's fork of HAfAH, the account history application for HAF, with no change to its SQL. Pixamind's `setup --with-apps` installs it in PAF's database, and Pixamind calls `hafah_backend.*`; the public nodes do not serve its own API. Its schemas and roles keep HAfAH's names (`hafah_backend`, `hafah_endpoints`, `hafah_owner`, `hafah_user`). | PL/pgSQL | a PAF database | Hive HAfAH 1.28.8 |
| [`pixamind`](https://github.com/pixagram-blockchain/pixamind) | The social indexer and social API: posts, votes, follows, communities, notifications, promoted posts, NFT market pages, an event outbox. Successor of `pixagram-blockchain/hivemind` and API-compatible with it. Image `pixarex/pixamind:<version>`. | Python + PL/pgSQL, optional Rust API server | a PAF database with `reputation_tracker` | Hivemind 1.28.8 |
| [`pixaclient`](https://github.com/pixagram-blockchain/pixaclient) | The JavaScript/TypeScript client, published on npm as **`@pixagram/dpixa`**: JSON-RPC with failover, signing, keys, memos, NFT and Pixamind helpers. Successor of `pixagram-blockchain/dpixa`. | TypeScript | a public node | dhive |
| [`bigmac-feed`](https://github.com/pixagram-blockchain/bigmac-feed) | The price feed every witness runs: values 1 PXS at one local Big Mac and publishes `1.000 PXS = N PIXA` every hour, with PIXA valued on Coinstore's order book and the Pixa Markets pool. Holds the Big Mac price files `latest.csv` and `delivery.csv`. Image `pixarex/bigmac-feed:<version>`, with its own versions: v1.6.0 since 2026-12-15. | Go | a node to broadcast through | — |
| [`information`](https://github.com/pixagram-blockchain/information) | The documentation: 22 sections of Markdown, from concepts to protocol reference. Rendered as the wiki at [pixa.org/wiki](https://pixa.org/wiki/). | Markdown | — | — |

Repositories outside that list that you will need:

| Repository | Use it for |
|---|---|
| [`pixa-node-witness`](https://github.com/pixagram-blockchain/pixa-node-witness) | The two-container deployment for a block producer: `pixacore` (hived) + `bigmac-feed`. Named `witness` until December 2026. |
| [`pixa-node-api`](https://github.com/pixagram-blockchain/pixa-node-api) | The full public API node: hived, PAF, Pixamind, the Jussi gateway (OpenResty), Caddy TLS. Named `pixagram-node` until December 2026. |
| [`pixa.org`](https://github.com/pixagram-blockchain/pixa.org) | The developer site: home, block explorer, node operator guide (`witness.html`), Big Mac page, the wiki build, and these skills. |
| [`pixagram-skill`](https://github.com/pixagram-blockchain/pixagram-skill) | The original single-file agent skill (deltas from Hive), with a summary of hardforks 31 and 32; the `pixa-*` skills go deeper, topic by topic. |
| [`witness-status`](https://github.com/pixagram-blockchain/witness-status) | The witness status page and a CLI health check (`npx github:pixagram-blockchain/witness-status#<commit> --check`). |

**Old names still resolve to old code.** `pixagram-blockchain/pixagram` (node), `dpixa` (client) and
`hivemind` (indexer) still exist and stop at the pre-HF31 state. Do not link them: `pixacore`, `pixaclient`
and `pixamind` hold their whole history, so a permalink to an old commit works there with the same hash,
and the wiki cites every commit in the new repositories.

## Where the documentation lives

| You need | Read |
|---|---|
| Concepts, tokens, governance, guides, protocol and API reference | [pixa.org/wiki](https://pixa.org/wiki/) = the `information` repo. Every protocol number is on `21-reference/chain-parameters.md`. It covers hardforks 31 and 32: start at `07-governance/hardfork-31.md` and `07-governance/hardfork-32.md`. Pages measured on the 1.30 network say so and keep their measurements. |
| What hardfork 32 changes, exactly | `pixacore/doc/hf32-conversions-and-witness-lists.md`, wiki `07-governance/hardfork-32.md`, `pixacore/libraries/protocol/hardfork.d/1_32.hf` |
| What hardfork 31 changes, exactly | `pixacore/doc/hf31-nft-and-voting-bar.md`, `pixacore/doc/hf31-reward-curve.md`, `pixacore/libraries/protocol/hardfork.d/1_31.hf` |
| One operation, field by field | `pixacore/doc/devs/operations/NN_<name>.md` (e.g. `00_vote.md`, `37_nft.md`) |
| Earlier releases | `pixacore/doc/hf30-security-upgrade.md`, `pixacore/doc/upstream-1.28.8-merge.md` |
| Building hived | `pixacore/doc/building.md`, `pixacore/CLAUDE.md` (build, tests, hardfork rules, Pixa's currency names) |
| Witness parameters | `pixacore/doc/witness_parameters.md` |
| What an app on PAF sees from 1.31.0, and from 1.32.1 | `paf/doc/pixa_node_1.31.0.md`, `paf/doc/pixa_node_1.32.1.md`; PAF in general: `paf/README.md`, `paf/src/hive_fork_manager/Readme.md` (upstream's text, which says HAF) |
| The social API | `pixamind/docs/pixamind/API.md`, `NFT.md`, `EVENTS.md`, `PROMOTED_POSTS.md`, `ARCHITECTURE.md`, `OPERATIONS.md`, `MIGRATION.md` |
| The JS client | `pixaclient/README.md` (full guide), `pixaclient/CHANGELOG.md`, generated reference in `pixaclient/documentation/` (Markdown) and `docs/` (HTML) |
| The price feed | `bigmac-feed/README.md` (flags, fair-value rules, price-file rules) |
| Running a witness | `pixa-node-witness/README.md`, [pixa.org/witness.html](https://pixa.org/witness.html), wiki `10-node-operators/become-a-witness.md` |
| Running an API node | `pixa-node-api/README.md`, wiki `10-node-operators/run-an-api-node.md` |
| Anything Pixa did not change | [Hive developer docs](https://developers.hive.io/) |

When two sources disagree, trust them in this order: the code (`pixacore`) > the repo's own `doc/` and README
at its latest commit > the wiki > older skill files. The wiki pins commits and dates in its status lines; read
them.

## Pixa in one table (deltas from Hive)

| | Hive | Pixa |
|---|---|---|
| Liquid token | HIVE | **PIXA** |
| Second token | HBD | **PXS** (Pixa Supra), valued at one Big Mac by the witnesses' feed, not at 1 USD. It promises no price: do not call it stable or pegged |
| Stake | VESTS (Hive Power) | VESTS, shown as **Pixa Power (PXP)**; 1 VESTS ≈ 1 PIXA |
| Key prefix | `STM` | **`PIX`** |
| Chain ID | Hive's | ASCII `pixagram` padded to 32 bytes: `706978616772616d` + 48 zeros |
| Treasury | `hive.fund` (DHF) | **`pixa.omnibus`** (DPF), PXS only |
| Inflation split | 65 content / 10 DHF / 10 witness / 15 vesting | **70 / 15 / 15 / 0** — no passive yield, PXS interest locked at 0 |
| Curation | 50% | **40%** |
| Block size | 64 KiB voted | up to **2 MiB** voted; `custom_json` up to 64 KiB; artworks are stored in the post as data URIs |
| Communities | `hive-NNNNNN` | `portal-NNNNNN` |

Details: wiki `09-developers/differences-from-hive.md` and the `pixa-architecture` skill.

## Which skill next

| Task | Skill |
|---|---|
| Understand how the parts fit, where data lives, how a read and a write travel | `pixa-architecture` |
| Conversions between PIXA and PXS, restricted accounts, the witness lists, the move to 1.32.1 | `pixa-hf32` |
| Anything touching votes, rewards, NFTs, field names or node versions around 21 December 2026 | `pixa-hf31` |
| Build an app, a bot, an indexer or an app on PAF | `pixa-app-development` |
| Run a block producer and its price feed | `pixa-witness-node` |
| Run a public API node (PAF + Pixamind + gateway) | `pixa-api-node` |

## Public endpoints

`https://api.pixagram.com` (primary). Other full nodes on the same chain: `https://pixarex.net`,
`https://merlion.surf`, `https://blockforge.lol`, `https://boitata.quest`, `https://pixa-dubai.xyz`, `https://whaleapi.net`.
P2P seed: `api.pixagram.com:2001`. There is no public testnet; `pixagram.dev` no longer serves an API.
