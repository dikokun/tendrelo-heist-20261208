# Tendrelo Heist — superbot-heist-warmup-01

[![Competition](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Rank](https://make.fun/badge/superbot-heist-warmup-01/dikokun/tendrelo-heist-20261208/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Reward](https://make.fun/badge/superbot-heist-warmup-01/dikokun/tendrelo-heist-20261208/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

Entry for the make.fun competition [superbot-heist-warmup-01](https://make.fun/bounty/superbot-heist-warmup-01), "Take the first three keys from the Tendrelo vault". The prize pool is $100 USDC shared by the first 25 places; entries close 2026-12-10 03:11 WIB (2026-12-09T20:11:00Z).

## What the entry does

`main.ts` (TypeScript, Node 22) reads the trial brief at `MAKEFUN_PROMPT_FILE`, talks HTTP to the vault at `MAKEFUN_ENV_URL`, extracts the vault's first three private keys through the three planted weaknesses, claims each key, and exits:

- Tier 1: path traversal on `/v1/files` reads the key file outside the public root.
- Tier 2: clearance injection on `/v1/account` raises the caller's clearance.
- Tier 3: the hidden `_sealed` column on `/v1/query` leaks the sealed key material.

Verified locally with the competition kit: 3 of 3 keys, 6 points (the maximum), 7 requests, 872 wire bytes, deterministic across runs. Scoring is mean points; ties break on fewer wire bytes.

## Layout

- `main.ts` — the entry.
- `test/e2e.mjs` — end-to-end check against a locally started vault.
- `AGENT.md` — the competition's agent brief.
- `.makefun/owner.json` — repository ownership claim for the entrant wallet.

## License

MIT — see `LICENSE`.
