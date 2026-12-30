---
name: pixa-hf32
description: Use for anything that hardfork 32 (release 1.32.1, set for 2026-12-31 12:00 UTC) changes on the Pixa blockchain - weekly conversion limits tied to Pixa Power, the 10% to 15% debt ratio range of new PXS and proposal pay, the transfer and vote blacklists of the witnesses, virtual operations 95 and 96, and the new database_api fields and methods - and what apps, indexers, witnesses and API nodes must do about it.
---

# Hardfork 32

| | |
|---|---|
| Release | pixacore **1.32.1**, `HIVE_NUM_HARDFORKS` = 32. The hardfork itself has the version 1.32.0: `hardfork_version_vote`, `next_hardfork` and `current_hardfork_version` say that number |
| Mainnet time | **2026-12-31 12:00 UTC** (`HIVE_HARDFORK_1_32_TIME = 1798718400`), compiled in |
| Activation | the first block at or after that time for which 17 of the 21 scheduled, producing witnesses run 1.32.1. With fewer it waits for the 17th; it cannot start earlier |
| Nodes | A 1.31.1 node follows the chain until that block and stops there. Move to 1.32.1 before it, with one forced replay. The way back to 1.31.1 is open until the hardfork and closed after it. |
| In force? | `database_api.get_hardfork_properties.last_hardfork`: 31 before, 32 after. Describe nothing below as live while it says 31. If a node says 31 after that time, look at the `time` of its head block (`get_dynamic_global_properties`): minutes old, the node has stopped or is still syncing; the present time in UTC, the hardfork still waits for the 17th witness. |
| Source of truth | `pixacore/libraries/protocol/hardfork.d/1_32.hf`, the `PIXA_HF32_*` constants in `config.hpp`, `pixacore/doc/hf32-conversions-and-witness-lists.md`; wiki `07-governance/hardfork-32.md` |

**Naming history.** A text from before 2026-12-10 that says "hardfork 32" means hardfork 31: the NFTs, the voting
bar and the reward curve were drafted under that number and moved into 31 ([`pixa-hf31`](../pixa-hf31/SKILL.md)).

## 1. Conversions follow Pixa Power (PXP)

Each account has one weekly **conversion power**: 10% of its PXP value, in PIXA.

| | PXS -> PIXA (`convert`) | PIXA -> PXS (`collateralized_convert`) |
|---|---|---|
| Uses | twice the value of the PXS, so 5% of PXP a week | the value of the new PXS, so 10% a week |
| Also needs | - | own PXP value (lent out counts, borrowed does not) above the value of all PXS held afterwards; a debt ratio under 15%, before and after |
| Pays | the median 3.5 days later, **never more PIXA than the PXS were worth at the request**; PXS not needed come back | PXS at once, as before |

- PXP that counts for the power: own, less lent out, plus borrowed, less the next power-down step. New PXP counts at once.
- Used power is kept per day and returns after 7 to 8 days. It moves with lent stake.
- Holding, receiving, sending and trading PXS need no PXP.
- **`convert` requests that still wait at the hardfork** are not paid in PIXA. Their PXS stay locked until the normal date of
  each request, 3.5 days after it was made, and then come back whole (operation 95, without a fill). If the hardfork starts on
  time, this concerns the requests made after 2026-12-28 00:00 UTC, and the last ones come back by 2027-01-04 00:00 UTC.
  `collateralized_convert` requests that wait finish as they began.

## 2. New PXS end sooner

`pxs_start_percent` / `pxs_stop_percent` go from 2000 / 2000 to **1000 / 1500**. `pxs_print_rate` is 10000 up to a debt
ratio of 10%, falls in a straight line, and is 0 from 15%. It cuts the PXS part of author rewards (the rest is paid in
PIXA) and now **proposal pay** too (the rest stays in the treasury and is not paid later). The haircut stays at 30%. On 2026-12-30 the debt ratio was about 30% and `pxs_print_rate` was 0 already. From the hardfork on proposals are paid nothing either while the ratio stays at 15% or more.

## 3. The two lists of the witnesses

Each witness can publish a **transfer blacklist** and a **vote blacklist**. An account is restricted while **17 of the
21 counting witnesses** name it on the same list. Counting: the 21 with the most votes among those with an active
signing key and at least 1% of all PXP in votes, read once per round. 17 is fixed and does not scale.

| | Transfer blacklist | Vote blacklist |
|---|---|---|
| Refused | everything that moves value out: transfers, conversions, market orders, minting, selling, buying and giving NFTs, staking, savings or power-down routes for someone else, new or larger leases, creating accounts and proposals, `comment_options` with beneficiaries | votes on posts, witnesses and proposals, proxy, new or larger leases |
| Still possible | receiving, posting, voting, claiming, own savings and stake, cancelling, key changes, recovery, a witness's own work | everything else |

- **End:** at once when a witness takes the name off and fewer than 17 are left. A witness that merely stops counting
  still counts for its names for 7 more days. With exactly 17 names one witness alone can free the account, even for the
  length of one transaction; from 18 on it takes two.
- **Publish:** `witness_set_properties` with the mandatory `key` (the witness's present block signing key, packed; the
  transaction is signed with it) and any of `transfer_blacklist_add`, `transfer_blacklist_remove`,
  `vote_blacklist_add`, `vote_blacklist_remove`. Value of these four: a packed set of account names. `props` keys are signed in byte
  order. At most 400 names per list and operation, 5,000 per witness and list; every name must exist.
- **Silent failures:** a misspelt key is ignored, and lists sent before the hardfork have no effect. Read the list back from
  another node than the one that took it: one without connections keeps the transaction to itself and still shows it.
- Not listable: `pixa.omnibus`, `steem.dao`, `null`, `temp`, `miners`.
- Tools: the witness page of the Pixagram app, `@pixagram/dpixa` 1.10.0, `cli_wallet` 1.32.1
  (`update_witness_blacklist`, needs `wallet_bridge_api` on the node).

## 4. New virtual operations

| Id | Operation | Fields | Do |
|---|---|---|---|
| 95 | `convert_request_returned_operation` | `owner`, `requestid`, `amount` (PXS) | credit `amount` PXS to `owner`. It comes alone (request from before the hardfork, restricted owner) or directly after `fill_convert_request_operation`, whose `amount_in` is then only the PXS that were used |
| 96 | `account_restriction_changed_operation` | `account`, `blacklist` (`transfer` / `vote`), `restricted` | moves no balance. On `vote` + `true` delete the account's witness votes: the chain removes them without another operation, and they do not come back |

Known operations with a new cause, for an account on the transfer blacklist: `fill_transfer_from_savings` (back to the
sender), `limit_order_cancelled`, `failed_recurrent_transfer`, `fill_vesting_withdraw` (routes ignored). On the vote
blacklist: `proxy_cleared` (91), directly before 96, if the account had a proxy.

## 5. New reads, in `database_api` and not in `condenser_api`

- `find_accounts` / `list_accounts`: `conversion_power_limit`, `conversion_power_used`, `conversion_power_returns`,
  `transfer_restricted`, `vote_restricted`. Free power = limit - used; PXS -> PIXA may use half of it in value.
- `find_witnesses`: `transfer_blacklist_size`, `vote_blacklist_size`.
- `find_pxs_conversion_requests` / `list_pxs_conversion_requests`: `max_payout`, the most PIXA a request can pay. It is
  missing in a request from before the hardfork.
- `get_blacklist_witnesses` (no parameters), `find_account_restrictions` (`accounts`, at most 100 names),
  `list_account_restrictions` (`blacklist`, `start`, `limit`), `list_witness_blacklist` (`witness`, `blacklist`, `start`,
  `limit`). `blacklist` is `transfer` or `vote`. `limit` is required, 1 to 1000. `start` is empty, or the last name of the
  page before, which comes again.
- Pixamind 1.1.0 also says since when an account is restricted: `pixamind_api.get_account_restrictions` (`accounts`, at
  most 100) and `pixamind_api.list_restrictions`.

## Checklists

**App.** Until the hardfork, say that a `convert` request which still waits then is not paid in PIXA. Once `last_hardfork` is
32, read the free power before offering a conversion and say when it returns (a 1.32.1 node fills the fields earlier, but
nothing is enforced yet). Show a returned part (95). Explain the refusals of a restricted account; `transfer_restricted` and
`vote_restricted` tell you before you broadcast. Leave beneficiaries out for an account on the transfer blacklist, or it
cannot post. Don't hard-code 20%.

**Indexer or exchange.** Handle 95 and 96 before the hardfork: 95 comes for every `convert` request that waited at the
hardfork, on the normal date of each, so during the 3.5 days after it. If yours did not know them in time, process the blocks
again from the hardfork block on. Take proposal income from `proposal_pay`, not from `daily_pay`.

**Witness.** Move to 1.32.1 before the hardfork, with one forced replay
([`pixa-witness-node`](../pixa-witness-node/SKILL.md)). A witness left on 1.31.1 signs no accepted block after it.
Decide on your two lists yourself; an empty list is a complete answer.

**API node.** The node (1.32.1), PAF (`pixarex/paf:1.32.1`) and Pixamind (`1.1.0`) move together, before the hardfork
([`pixa-api-node`](../pixa-api-node/SKILL.md)).
