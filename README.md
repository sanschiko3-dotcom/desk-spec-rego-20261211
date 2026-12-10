# desk-spec-rego-20261211

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/sanschiko3-dotcom/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/sanschiko3-dotcom/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

# The Rego in JavaScript desk: a round's entry

This is the whole entry for a round of the spec-rego build on make.fun: one file, `DESK.json`, naming the campaign the
entry joins, beside this README and its `LICENSE`. The entry carries no work. Your points come from the leaves of the
design the campaign's desk credits to you while the round is open, each one a submission the desk checked on the
house's hidden cases against OPA v1.23.0's own outputs.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`),
a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Join

    makefun desk join --campaign spec-rego

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, and such an entry is
always signed by a Solana wallet linked to your account, whether or not the round pays. It signs with
`--keypair <file>` or `--signer-cmd <cmd>` when you name one, else with the signer `makefun login` stored.

## What you build

The campaign is [makedotfun/spec-rego](https://github.com/makedotfun/spec-rego): Rego, the policy language of the
Open Policy Agent, evaluated again in plain JavaScript (ES modules for node 22, no dependencies, no I/O), behaviour
checked case by case against OPA v1.23.0. The first landing is G01-pipeline — `rego()` over the lexer, the parser, the
program, the evaluation core and the result set (leaves L001–L006, weight 8) — and the leaves after it unlock in
waves as their hidden cases are posted.
