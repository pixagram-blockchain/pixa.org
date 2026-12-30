---
name: pixa-api-node
description: Use when deploying, sizing, verifying, upgrading or troubleshooting a public Pixa API node - hived with API plugins, PAF (Pixagram's HAF) on PostgreSQL, Hivemind or Pixamind, the Jussi gateway and Caddy - from the pixa-node-api repository, including the move to 1.32.1 and from Hivemind to Pixamind.
---

# Running a Pixa API node

An API node serves the public JSON-RPC (chain and social) and **produces no blocks**. For block production use
`pixa-witness-node`; never add a witness to a public API box. Sources: `pixa-node-api/README.md`, wiki
`10-node-operators/run-an-api-node.md`, `pixamind/README.md`, `pixamind/docs/pixamind/MIGRATION.md`,
`pixamind/docs/pixamind/OPERATIONS.md`, `paf/README.md`.

## The stack (`pixa-node-api`)

| Service | Image (repo pins for 1.32.1) | Role |
|---|---|---|
| `pixacore` | `pixarex/pixacore:1.32.1` | consensus hived with 11 API plugins: `metadata account_history_rocksdb account_history_api database_api account_by_key_api network_broadcast_api reputation_api market_history_api condenser_api block_api rc_api` |
| `paf` | `pixarex/paf:1.32.1` | PAF: a second hived + PostgreSQL 17 (`sql_serializer`) |
| `pixamind_setup` / `pixamind_sync` / `pixamind` | `pixarex/pixamind:1.1.0` | one-shot schema setup, block processor, PostgREST social API |
| `jussi` | `openresty/openresty:alpine` | routes social and `pixamind_*` methods to Pixamind, the rest to hived; keeps the field names clients see the same before and after 1.31 |
| `ssl-proxy` | `caddy:alpine` | TLS, certificates for `SITE_ADDRESS` |

Order of dependencies: hived → PAF → (reputation_tracker, PAFAH) → Pixamind → Jussi → Caddy.

**Names.** From 1.31.1 images and services are named after their repositories. Up to 1.30.1 the services were
`pixagram`, `pixagram_haf`, `hivemind_setup`, `hivemind_sync`, `hivemind` (containers `pixagram_container`,
`pixagram_haf_container`, `hivemind_sync_container`, `hivemind_container`) and the images
`pixadock/pixagram`, `pixadock/pixagram-haf`, `pixadock/hivemind`. Two older names stay on purpose: the data
directories `pixagram/` and `pixagram-haf/`, and inside PostgreSQL the role `hivemind` and the schemas
`hivemind_app`, `hivemind_endpoints`. A node that still runs 1.30.1 has the old service names until it upgrades:
check with `docker compose config --services`.

**`haf` is now `paf`.** Pixagram's HAF was named PAF and its repository `paf` on 2026-12-26; in `pixa-node-api` the
service `haf` then became `paf` and its container `paf_container`. The image was `pixarex/haf` up to 1.31.1 and is
`pixarex/paf` from 1.32.1, and nothing inside the database is renamed (`haf_block_log`, `haf_admin`, `hive`, `hafd`).
A node set up before that has the service `haf` until its operator pulls.

## Size and setup

- **4 vCPU / 16 GB / 100 GB SSD.** Measured at 1.75 M blocks: 5.4 GB RAM resident (PSS), 0.21 vCPU steady,
  ~15 GB disk. Chain data grows with artworks (posts carry images).
- PAF ships `shared_buffers = 16GiB`. **Below ~24 GB RAM, Postgres will not start** until you drop an override in
  `pixagram-haf/haf_postgresql_conf.d/local.conf` (e.g. `shared_buffers = 2GB`, `effective_cache_size = 4GB`,
  `maintenance_work_mem = 512MB`).
- NTP-synchronised clock (Debian cloud images often ship none: install `chrony`).

```bash
git clone https://github.com/pixagram-blockchain/pixa-node-api.git && cd pixa-node-api
echo 'SITE_ADDRESS=api.example.com' > .env && chmod 600 .env     # default :80 = plain HTTP, no ACME
docker compose up -d && docker compose logs -f paf
```

Ports: 80/443 public (API), 2001 public (hived P2P), 2002 public (PAF P2P); 7777 hived, 7778 Pixamind, 7779 PAF
HTTP and 8092 PAF websocket are meant for the server itself, but the compose file publishes them on every interface, and
Docker passes the server's own firewall. Block them in your provider's firewall, or bind them to `127.0.0.1` (wiki
`10-node-operators/run-an-api-node.md`, "Close the local ports"). `pixamind_setup` must exit 0 before sync and API start. Keep `metadata` in the plugin list
(otherwise every profile reads empty). `Permission denied` → `docker compose run --rm init_permissions`. Never
`chown` all of `./pixagram-haf`: `haf_db_store` belongs to PostgreSQL. If it has happened, `docker compose restart paf` gives it back.

## Verify

```bash
curl -s -X POST https://your-host -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_dynamic_global_properties","params":[],"id":1}'
curl -s -X POST https://your-host -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"bridge.get_ranked_posts","params":{"sort":"created","tag":"","limit":1},"id":1}'
```

Compare `head_block_number` with `https://api.pixagram.com`. Indexer progress (Hivemind and Pixamind alike):
`hivemind_app.hive_state.last_completed_block_num`. Pixamind: `pixamind_api.get_info` (`context.stage` =
`live`, `processed_block_age_seconds`), `pixamind info`, Prometheus with `--prometheus-port`.

## Upgrades

Never delete `block_log*`. Everything else is derived. A hived version change needs
`--force-replay --exit-before-sync`, and PAF and the indexer are wiped and synced again together. Pull the new
images first, while the old stack still serves, and stop it only afterwards. Keep the `&&`: they make sure that a
failed download never stops the stack:

```bash
git pull &&
grep image: docker-compose.yml &&           # must show the new version
# a docker-compose.override.yml with a section `haf:` has to say `paf:` now, or Compose refuses every command
docker compose pull &&                      # if this fails, the rest doesn't run: nothing has changed
docker compose down --remove-orphans &&     # stops the stack, also under earlier service names
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore &&
sudo rm -rf pixagram-haf/haf_db_store pixagram-haf/blockchain pixagram-haf/logs pixagram-haf/p2p &&
docker compose up -d
```

At the end `docker compose ps` has to show the services as `Up`. An interrupted replay (Ctrl+C, a lost SSH connection)
leaves the stack off or `pixacore` restarting: run the block again.

Jussi needs no restart after `down` and `up`: it starts with the stack. It needs one
(`docker compose restart jussi`) only when Pixamind's container is recreated under a running Jussi: it then
answers 502 on `bridge.*`.

### To 1.32.1 (hardfork 32, set for 2026-12-31 12:00 UTC)

These are the commands above. What is particular:

- **Move before the hardfork.** 1.31.1 follows the chain until then. At the hardfork both hived and PAF's hived of 1.31.1
  stop, and the API of that node serves an old head until it has moved. Going back to 1.31.1 is possible until the hardfork,
  with the same replay and resync, and not after it.
- **Node, PAF and Pixamind move together**: `pixarex/pixacore:1.32.1`, `pixarex/paf:1.32.1` (no longer
  `pixarex/haf`) and `pixarex/pixamind:1.1.0`.
- **Never pull and then only `up -d`.** The new images refuse the state files of 1.31.1.
- **Downtime.** Measured in December 2026 on a four-core machine: the node was away for 86 to 111 seconds, and the posts for
  9 to 11 minutes, until Pixamind had caught up. If an application uses the node, point it to another one until then.
- PAF learns the operations 95 and 96. Pixamind 1.1.0 adds `pixamind_api.get_account_restrictions` and
  `pixamind_api.list_restrictions`.
- The new `database_api` methods need no new route: Jussi already sends that namespace to hived.
- **Verify.** `database_api.get_version` -> 1.32.1; `database_api.get_hardfork_properties` -> `last_hardfork` 31 before the
  hardfork and 32 after it; `database_api.get_blacklist_witnesses` answers with `required` 17.

### To 1.31.1 (hardfork 31, 2026-12-21 12:00 UTC)

The record of that move. A node still on 1.30.1 goes straight to 1.32.1 with the commands above; for it the renamed services
and field names still matter. `pixa-node-api` pinned the 1.31.1 images from 2026-12-12 until 1.32.1. What was particular:

- **1.31.1, not 1.31.0.** 1.31.0 has binaries and no Docker image (its full build did not compile). 1.31.1 is
  the same node with the build fixed; both vote for the same hardfork.
- **The services were renamed** (see Names). After `git pull` the old services are gone from the compose file:
  `docker compose stop pixagram` finds nothing, and without `--remove-orphans` the old containers keep running
  and hold the ports. A `docker-compose.override.yml` headed `pixagram:`, `pixagram_haf:` or `hivemind:` stops
  Compose with `service "pixagram" has neither an image nor a build context specified`: rename its sections.
  Scripts, cron jobs and monitoring that call the old names have to change.
- **Downtime.** In the repository's check (2026-12-12, four cores) a stack on 1.30.1 and Hivemind served posts
  again as 1.31.1 and Pixamind 13 minutes after the upgrade began.
- **Verify.** `pixamind_api.get_info` → `name` `pixamind`;
  `pixamind_nft.list_market` and `database_api.find_comments` answer through the gateway. `Could not find API
  pixamind_api` means the gateway config is older than 1.31.1.
- **At the fork** a hived or a PAF still on 1.30.1 stopped following the chain. The state layout changed: replay.
- PAF built on pixacore 1.31 knows op 37 `nft_operation`, 93 `nft_sold_operation`, 94 `nft_royalty_operation`.
  A fresh database gets them from the node; a kept database gets them through the extension update
  (`operation_types_update.sql`). `body_value` JSON then mixes Hive names (blocks synced before) and Pixa names
  (after): apps must read both (`paf/doc/pixa_node_1.31.0.md`).
- The 1.31 node writes Pixa field names itself and reads both. The gateway keeps its rename tables, so a
  client sees the same names before and after; its request table sends the node names it accepts. It routes
  `pixamind_api`, `pixamind_content`, `pixamind_graph`, `pixamind_feed`, `pixamind_nft` and
  `database_api.find_comments`/`find_votes`/`list_votes` to Pixamind.
- **As of 2026-12-12** the images `pixarex/pixacore:1.31.1`, `pixarex/haf:1.31.1` and `pixarex/pixamind:1.0.0`
  were on Docker Hub and `pixa-node-api` pinned them. `api.pixagram.com` and `api.pixtopia.net` still answered
  1.30.1 that day: re-check a node's version before assuming which names and methods it has.

### `haf` → `paf` on a node that runs

Take the move to 1.32.1 above: it brings the new name as well. The rename has no commands of its own any more: they were for a
node on 1.31.1, and now they would start new images on old state files. A `docker-compose.override.yml` with a section
`haf:` has to say `paf:` after the pull, or Compose refuses every command. Then fix what calls `docker compose ... haf` or
`haf_container`.

On 1.31.1 the rename needed no replay and no resync. Run on a synced stack on 2026-12-26: both nodes at the head 61 s after
the stop, the social API serving posts after 106 s, the same PostgreSQL cluster, Pixamind's setup run again without a
migration, Jussi not restarted.

### Hivemind → Pixamind

Pixamind is a drop-in replacement: same schemas (`hivemind_app`, `hivemind_endpoints`), roles, entrypoint
commands (`setup`, `install_app`, `uninstall_app`, `sync`, `server`) and JSON-RPC answers, plus `pixamind_*`
namespaces, promoted posts, NFT indexing, the event outbox, post history and a shared feeds cache.

- Its context in PAF is **non-forking** (irreversible blocks only, like upstream); Pixa's Hivemind used forking
  mode. A **resync is recommended** (MIGRATION.md).
- Order: PAF → `reputation_tracker` → PAFAH → Pixamind `setup` (PAF's admin role, `haf_admin`; `--with-apps` installs the two before it) → `sync` → `server` (PostgREST + nginx
  rewriter) or the Rust `pixamind-api` in place of both.
- Settings: `PIXAMIND_CHAIN=pixa` (default), `--pixamind-events` (off by default; needed for
  `pixamind_api.get_events`), `--pixamind-feed-cache`, `--pixamind-post-history`, `--community-start-block 1`.
- Compose variable `PIXAMIND_IMAGE` replaces `HIVEMIND_IMAGE`.
- Compare old and new before switching traffic: `pixamind corpus` + `pixamind apidiff`; projection fingerprints
  with `pixamind integrity`.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Postgres exits at start on a small box | `shared_buffers` 16 GiB: add the override above |
| `bridge.*` → 502 after an upgrade | `docker compose restart jussi` |
| Profiles empty | `metadata` plugin missing |
| `Inconsistency occurs. A new index is created` | image version changed (1.31.1 to 1.32.1): the upgrade above, a forced replay for the node and wiped data for PAF. Or a plugin was added with the old state file: delete `shared_memory.bin`, replay |
| `Blockchain config from shared memory file mismatch` | image version changed: forced replay |
| `Inconsistency in last irreversible block`, and `pixacore` restarts again and again | the node was stopped hard (power loss, a killed Docker). Run `docker compose stop pixacore`, then `HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore`, then `docker compose up -d` |
| hived not running after reboot while PAF/Caddy look healthy | restart policy missing (the repo sets `unless-stopped`) |
| 413 on large posts | request body over nginx's 1 MiB; raise `client_max_body_size` only if you mean to accept bigger posts |
