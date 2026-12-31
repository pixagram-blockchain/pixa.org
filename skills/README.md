# Pixa skills for AI agents

Seven skill files that give Claude Code, Codex and similar agents working knowledge of the Pixa blockchain
ecosystem: how the repositories fit together, where the documentation lives, how to build applications, and
how to run witness and API nodes. They are written against the code of `pixacore`, `paf`, `pixamind`,
`pixaclient`, `bigmac-feed`, `pixa-node-witness` and `pixa-node-api` at their `main` branches of 2026-12-10/11, brought up to the releases of 2026-12-12, and cover
hardfork 31 (release 1.31.1, mainnet since 2026-12-21 12:00 UTC). `pixa-hf32` describes hardfork 32 (release 1.32.1,
mainnet since 2026-12-31 12:00 UTC), and the node skills are at 1.32.1. The price feed is described as of `bigmac-feed`
v1.6.0, released on 2026-12-15. PAF and PAFAH are the names Pixagram's forks of HAF and HAfAH took on 2026-12-26;
the repository `paf` was `haf` until then.

| Skill | Load it when |
|---|---|
| [`pixa-ecosystem`](pixa-ecosystem/SKILL.md) | Always first: the repository map, where each document lives, deltas from Hive, which skill next |
| [`pixa-architecture`](pixa-architecture/SKILL.md) | How hived, witnesses, PAF, Pixamind, the gateway and clients fit; where data lives; economic design |
| [`pixa-hf31`](pixa-hf31/SKILL.md) | NFTs, the 3% voting bar, the capped_quadratic reward curve, Pixa field names, upgrade checklists |
| [`pixa-hf32`](pixa-hf32/SKILL.md) | Conversion limits, new PXS and proposal pay from 10% to 15%, the two witness lists, operations 95 and 96, checklists |
| [`pixa-app-development`](pixa-app-development/SKILL.md) | Reading and writing with `@pixagram/dpixa` or JSON-RPC, artworks, NFTs, payouts, PAF and Pixamind indexers |
| [`pixa-witness-node`](pixa-witness-node/SKILL.md) | Setting up, registering, feeding, monitoring and upgrading a block producer |
| [`pixa-api-node`](pixa-api-node/SKILL.md) | Deploying and upgrading a public API node, and moving from Hivemind to Pixamind |

`../skill/SKILL.md` is the single-file skill copied from
[pixagram-skill](https://github.com/pixagram-blockchain/pixagram-skill): the differences from Hive and
a summary of hardforks 31 and 32. These skills go deeper, topic by topic.

## Install

Claude Code loads skills from `~/.claude/skills/<name>/SKILL.md` (every project) or
`.claude/skills/<name>/SKILL.md` (one project). Copy the seven folders:

```bash
git clone --depth 1 https://github.com/pixagram-blockchain/pixa.org.git /tmp/pixa.org
mkdir -p ~/.claude/skills
cp -r /tmp/pixa.org/skills/pixa-* ~/.claude/skills/
```

Codex and other agents that read `AGENTS.md`: append the files you need,

```bash
cat /tmp/pixa.org/skills/pixa-*/SKILL.md >> AGENTS.md
```

Check it in a new session: ask "Which repository holds the Pixa node, and since when is hardfork 32 active?"
The agent should load `pixa-ecosystem` and answer `pixacore`, 2026-12-31 12:00 UTC.

## Keeping them true

The skills quote versions and dates. When a release, an image tag or an npm version changes, update the
"as of" lines (search for `as of`, `As of` and `State of the network`), above all in `pixa-hf31` ("Release state to verify"), `pixa-hf32` and the image
tables of `pixa-witness-node` and `pixa-api-node`. The price feed has its own releases: when `bigmac-feed`
moves, search for its version (`v1.6.0`) in `pixa-witness-node` and `pixa-ecosystem`, and in `../skill/SKILL.md`
through its own repository. Trust the code over these files when they disagree.
