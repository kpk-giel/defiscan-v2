# kpk USDC Prime — listing scaffold

Initial scaffold for the `kpk-USDC-Prime` project on defiscan. **Not yet ready to merge** — auto-generated artifacts and the Morpho v2 handler gap need to be resolved first.

## Vault under analysis

| Field | Value |
|---|---|
| Vault | [`0x4Ef53d2cAa51C447fdFEEedee8F07FD1962C9ee6`](https://etherscan.io/address/0x4Ef53d2cAa51C447fdFEEedee8F07FD1962C9ee6) (`kpk_USDC_Primev2`) |
| Protocol | Morpho v2 |
| Standard | ERC-4626 |
| Chain | Ethereum |
| Markets V1 Adapter | [`0x1d511811ACA9d8817a3e50F29CadFf6243A02902`](https://etherscan.io/address/0x1d511811ACA9d8817a3e50F29CadFf6243A02902) |
| Curator / Allocator Safe (2/4) | [`0xf8182E5827c06a47A985eC565A3bcd56437a97bE`](https://app.safe.global/settings/setup?safe=eth:0xf8182E5827c06a47A985eC565A3bcd56437a97bE) |

## Outstanding work

### 1. Morpho v2 handler support (blocker)

This vault runs on Morpho v2, which introduces primitives not modelled in defiscan's existing handlers:

- Markets V1 Adapter (single-adapter v2 mode used here)
- Idle liquidity buffer + `forceDeallocate` penalty
- Adapter-scoped role hierarchy (curator/allocator/guardian shape differs from v1 MetaMorpho)

The MetaMorpho v1 handlers used by [`Gauntlet-USDC-Prime`](../Gauntlet-USDC-Prime/) and [`Steakhouse-Prime-USDC`](../Steakhouse-Prime-USDC/) (`morphoMarkets`, `supplyQueue` array, `metaMorphoCap`) do not apply — the `config.jsonc` here intentionally omits them. A v2-equivalent handler set is needed before discovery produces complete data.

### 2. Pipeline artifacts to generate

Discovery and downstream steps haven't been run yet. Files that must be added before this listing can render on defiscan.info:

- [ ] `discovered.json` — run `l2b discover kpk-USDC-Prime` from `packages/config`
- [ ] `contract-tags.json` — generated during discovery / UI tagging
- [ ] `functions.json` — produced by **Scan Permissions** in the UI (needs `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`)
- [ ] `call-graph-data.json` — Slither-based call graph (requires Slither + solc-select setup)
- [ ] `funds-data.json` — produced by **Fetch Funds** in the UI (needs `defiscan-endpoints` service running)
- [ ] `governance.json` — authored via the Review Builder Governance editor
- [ ] `diffHistory.md` — auto-appended by discovery on each cycle
- [ ] `compiled-review.json` — produced by **Compile Review**, then copied into `packages/defiscan-frontend/public/data/kpk-USDC-Prime/`

### 3. Frontend assets

- [ ] `packages/defiscan-frontend/public/protocols/kpk-USDC-Prime.png` — protocol icon. Candidate source: `Morpho_USDC_Prime_L.png` in the kpk-docs-gitbook repo (`.gitbook/assets/`).
- [ ] `packages/defiscan-frontend/public/data/index.json` — append the entry for this project (handled automatically by the build, but verify after compile).

### 4. Hand-authored content to verify

- [ ] `resources.json` → `type: "x"` entry — KPK X/Twitter handle not yet added (unverified).
- [ ] `review-config.json` → expand admins/dependencies/funds descriptions once discovery surfaces the full Morpho contract graph and any per-market Chainlink feeds.
- [ ] `review-config.json` → `verified: true` — set via the Terminal "Mark as Verified" toggle once a researcher has reviewed the AI-generated content.

### 5. Coordination

- [ ] Reach out to deficollective (TG/Discord) before opening the upstream PR — confirm v2 handler roadmap and listing process.
