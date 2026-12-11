---
name: pixa-api-node
description: Use when deploying, sizing, verifying, upgrading or troubleshooting a public Pixa API node - hived with API plugins, HAF on PostgreSQL, Hivemind or Pixamind, the Jussi gateway and Caddy - from the pixagram-node repository, including the move to 1.31.0 and from Hivemind to Pixamind.
---

# Running a Pixa API node

An API node serves the public JSON-RPC (chain and social) and **produces no blocks**. For block production use
`pixa-witness-node`; never add a witness to a public API box. Sources: `pixagram-node/README.md`, wiki
`10-node-operators/run-an-api-node.md`, `pixamind/README.md`, `pixamind/docs/pixamind/MIGRATION.md`,
`pixamind/docs/pixamind/OPERATIONS.md`, `haf/README.md`.

## The stack (`pixagram-node`)

| Service | Image (repo pins as of 2026-12-11) | Role |
|---|---|---|
| `pixagram` | `pixadock/pixagram:1.30.1` | consensus hived with 11 API plugins: `metadata account_history_rocksdb account_history_api database_api account_by_key_api network_broadcast_api reputation_api market_history_api condenser_api block_api rc_api` |
| `pixagram_haf` | `pixadock/pixagram-haf:1.30.1` | a second hived + PostgreSQL 17 (`sql_serializer`) |
| `hivemind_setup` / `hivemind_sync` / `hivemind` | `pixadock/hivemind:1.28.8` | one-shot schema setup, block processor, PostgREST social API |
| `jussi` | `openresty/openresty:alpine` | routes social methods to Hivemind, the rest to hived; renames Hive field names to Pixa's |
| `ssl-proxy` | `caddy:alpine` | TLS, certificates for `SITE_ADDRESS` |

Order of dependencies: hived → HAF → (reputation_tracker) → Hivemind/Pixamind → Jussi → Caddy.

## Size and setup

- **4 vCPU / 16 GB / 100 GB SSD.** Measured at 1.75 M blocks: 5.4 GB RAM resident (PSS), 0.21 vCPU steady,
  ~15 GB disk. Chain data grows with artworks (posts carry images).
- HAF ships `shared_buffers = 16GiB`. **Below ~24 GB RAM, Postgres will not start** until you drop an override in
  `pixagram-haf/haf_postgresql_conf.d/local.conf` (e.g. `shared_buffers = 2GB`, `effective_cache_size = 4GB`,
  `maintenance_work_mem = 512MB`).
- NTP-synchronised clock (Debian cloud images often ship none: install `chrony`).

```bash
git clone https://github.com/pixagram-blockchain/pixagram-node.git && cd pixagram-node
echo 'SITE_ADDRESS=api.example.com' > .env && chmod 600 .env     # default :80 = plain HTTP, no ACME
docker compose up -d && docker compose logs -f pixagram_haf
```

Ports: 80/443 public (API), 2001 public (hived P2P), 2002 public (HAF P2P); 7777 hived, 7778 Hivemind, 7779 HAF
HTTP stay local. `hivemind_setup` must exit 0 before sync and API start. Keep `metadata` in the plugin list
(otherwise every profile reads empty). `Permission denied` → `sudo chown -R 1000:1000 ./pixagram ./pixagram-haf`.

## Verify

```bash
curl -s -X POST https://your-host -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_dynamic_global_properties","params":[],"id":1}'
curl -s -X POST https://your-host -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"bridge.get_ranked_posts","params":{"sort":"created","tag":"","limit":1},"id":1}'
```

Compare `head_block_number` with `https://api.pixagram.com`. Hivemind progress:
`hivemind_app.hive_state.last_completed_block_num`. Pixamind: `pixamind_api.get_info` (`context.stage` =
`live`, `processed_block_age_seconds`), `pixamind info`, Prometheus with `--prometheus-port`.

## Upgrades

Never delete `block_log*`. Everything else is derived. A hived version change needs
`--force-replay --exit-before-sync`; past releases also wiped HAF and resynced HAF + indexer together:

```bash
git pull && docker compose pull
docker compose stop pixagram
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixagram
docker compose up -d pixagram
docker compose stop pixagram_haf hivemind_sync hivemind hivemind_setup
docker compose rm -f pixagram_haf hivemind_sync hivemind hivemind_setup
sudo rm -rf pixagram-haf/haf_db_store pixagram-haf/blockchain pixagram-haf/logs pixagram-haf/p2p
docker compose up -d
docker compose restart jussi          # otherwise 502 on bridge.* (nginx cached the old upstream)
```

### To 1.31.0 (hardfork 31, 2026-12-21 12:00 UTC)

- **Before the fork**, both hived and the HAF hived must run 1.31.0, or they stop following the chain at the
  fork block. State layout changes: replay (or a 1.31.0 snapshot).
- HAF built on pixacore 1.31.0 knows op 37 `nft_operation`, 93 `nft_sold_operation`, 94 `nft_royalty_operation`.
  A fresh database gets them from the node; a kept database gets them through the extension update
  (`operation_types_update.sql`). `body_value` JSON then mixes Hive names (blocks synced before) and Pixa names
  (after): apps must read both (`haf/doc/pixa_node_1.31.0.md`).
- The 1.31.0 node writes Pixa field names itself and reads both. The gateway's renames become redundant for
  hived responses; check that the Jussi config does not rewrite text inside memos and post bodies, and never
  renames signed `witness_set_properties` keys (`hbd_exchange_rate`, `hbd_interest_rate`).
- **As of 2026-12-11** `pixagram-node` still pins 1.30.1 and Hivemind 1.28.8, and no 1.31.0 or Pixamind images
  are on Docker Hub. Wait for the repo update or build the images yourself
  (`pixacore`: `docker build --target=instance`; `haf`: its `Dockerfile` with the `hive` submodule; `pixamind`:
  `docker build -t pixadock/pixamind:local .` after `git clone --recurse-submodules`).

### Hivemind → Pixamind

Pixamind is a drop-in replacement: same schemas (`hivemind_app`, `hivemind_endpoints`), roles, entrypoint
commands (`setup`, `install_app`, `uninstall_app`, `sync`, `server`) and JSON-RPC answers, plus `pixamind_*`
namespaces, promoted posts, NFT indexing, the event outbox, post history and a shared feeds cache.

- Its HAF context is **non-forking** (irreversible blocks only, like upstream); Pixa's Hivemind used forking
  mode. A **resync is recommended** (MIGRATION.md).
- Order: HAF → `reputation_tracker` → Pixamind `setup` (HAF admin role) → `sync` → `server` (PostgREST + nginx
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
| `Inconsistency occurs. A new index is created` | plugin added with the old state file: delete `shared_memory.bin`, replay |
| `Blockchain config from shared memory file mismatch` | image version changed: forced replay |
| hived not running after reboot while HAF/Caddy look healthy | restart policy missing (the repo sets `unless-stopped`) |
| 413 on large posts | request body over nginx's 1 MiB; raise `client_max_body_size` only if you mean to accept bigger posts |
