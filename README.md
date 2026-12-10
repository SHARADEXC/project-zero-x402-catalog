# Project Zero — 25 pay-per-call AI APIs over x402

No API key. No signup. No KYC. **The payment is the credential.**

Project Zero is a live catalog of 25 pay-per-call AI research, verification, and action APIs on the [x402](https://x402.org) HTTP-native payment standard (v2 `exact` scheme, USDC on Base mainnet) — a positioned research toolkit: 10 core SKUs, a Research Pass bundle, and a secondary catalog. Call any endpoint without paying and you get an HTTP `402 Payment Required` challenge; pay it (EIP-3009 USDC transfer authorization) and the call executes. Failures, timeouts, and invalid input are **never charged**.

- **Canonical origin:** `https://x402-api-h11q.zai-ai.site`
- **Payment address (`payTo`):** [`0x40560Fa6E0908932Ab8F7bf8B2AFA18533e044Cc`](https://basescan.org/address/0x40560Fa6E0908932Ab8F7bf8B2AFA18533e044Cc)
- **Network / asset:** `eip155:8453` (Base mainnet) / USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Facilitator:** `https://facilitator.payai.network`
- **Live on Base mainnet since:** 2026-09-21

## The catalog

### Core toolkit (task order)

| Endpoint | Price/call | What it does |
|---|---|---|
| `POST /api/x402/research-pass` | **$0.05** | **FLAGSHIP BUNDLE** — one call, one receipt: cited quick answer + independent fact-check (verifies its own answer by default; pass a `claim` to target verification) + full ranked source list |
| `POST /api/x402/quick-brief` | $0.01 | Cited quick answer from one live web search — in seconds |
| `POST /api/x402/research-brief` | $0.05 | Cited research brief from 3–6 live sources, per-claim citations |
| `POST /api/x402/fact-check` | $0.02 | Claim verification with per-evidence stance + citations (3–6 full pages read) — never guesses |
| `POST /api/x402/web-search` | **$0.005** | RAW ranked web search results — clean JSON, no rewriting ($5 per 1,000 calls) |
| `POST /api/x402/page-read` | $0.01 | RAW page text extraction up to your char budget |
| `POST /api/x402/data-extract` | $0.04 | Extract up to 6 requested fields from one live page as JSON, each with verified evidence |
| `POST /api/x402/price-check` | $0.02 | Live asset price with engine-computed median + citations |
| `POST /api/x402/market-pulse` | $0.03 | Cited live snapshot of a crypto asset/sector (momentum, news drivers, risks) |
| `POST /api/x402/code-review` | $0.05 | Code review with severity-tagged findings, line hints, risk level |
| `GET /api/x402/wallet-balance` | $0.001 | Smoke-test SKU: live native-asset balance for any address on 6 chains (public RPCs) |

### Premium / experimental (parked — evaluate before production use)

| Endpoint | Price/call | What it does |
|---|---|---|
| `POST /api/x402/entity-brief` | $0.25 | Public-source entity enrichment: cited structured profile (out of active rotation) |
| `POST /api/x402/deep-dossier` | $1.00 | Multi-angle deep research dossier — 3-4 angles, one live search per angle, 8-14 full sources, two-pass synthesis with citations |

### Secondary catalog (live, stable)

| Endpoint | Price/call | What it does |
|---|---|---|
| `POST /api/x402/url-digest` | $0.02 | Structured digest of one live page with verbatim quotes |
| `POST /api/x402/qa-answer` | $0.02 | Answer grounded ONLY in one live page (never guesses) |
| `POST /api/x402/url-summary` | $0.02 | Distill the page you already have (no search step, fast) |
| `POST /api/x402/source-list` | $0.02 | Relevance-ranked reading list from one live search |
| `POST /api/x402/speech-synth` | $0.02 | Text-to-speech as base64 audio (7 voices, wav/pcm) |
| `POST /api/x402/image-brief` | $0.03 | Vision-language analysis of one image incl. all text-in-image |
| `POST /api/x402/transcribe` | $0.03 | Speech-to-text of a public WAV/WebM audio URL |
| `POST /api/x402/sentiment-scan` | $0.03 | Live-web sentiment with engine-computed stance breakdown |
| `POST /api/x402/compare-brief` | $0.05 | Cited head-to-head comparison of 2–4 subjects |
| `POST /api/x402/risk-passport` | $0.05 | Pre-action risk screening with branchable verdict |
| `POST /api/x402/image-gen` | $0.05 | Image generation (7 aspect ratios, self-contained base64) |
| `POST /api/x402/video-brief` | $0.10 | Structured video understanding (scenes, actions, on-screen text) |

Full input contracts and example responses for every SKU: **[llms.txt](https://x402-api-h11q.zai-ai.site/llms.txt)**.

## Quick start (any HTTP client)

```bash
curl -X POST https://x402-api-h11q.zai-ai.site/api/x402/quick-brief \
  -H "content-type: application/json" \
  -d '{"topic":"What changed in the Base ecosystem this week?"}'
# -> HTTP 402 with the PAYMENT-REQUIRED challenge (x402 v2 exact, USDC on Base)
# -> sign the EIP-3009 authorization, retry with the X-PAYMENT header
# -> HTTP 200: { ok, topic, answer, key_points[], sources[], ... }
```

## Quick start (official TypeScript SDK)

```bash
npm install @x402/fetch @x402/evm viem
```

```typescript
import { wrapFetchWithPaymentFromConfig } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm";
import { privateKeyToAccount } from "viem/accounts";

const account = privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`);
const fetchWithPayment = wrapFetchWithPaymentFromConfig(fetch, {
  schemes: [{ network: "eip155:8453", client: new ExactEvmScheme(account) }],
});

const res = await fetchWithPayment(
  "https://x402-api-h11q.zai-ai.site/api/x402/quick-brief",
  {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ topic: "What changed in the Base ecosystem this week?" }),
  }
);
const data = await res.json(); // 200 + PAYMENT-RESPONSE settlement header
```

## Quick start (Coinbase Developer Platform wallet)

The canonical x402 buyer stack with zero raw private keys — a CDP server wallet
pays the 402 challenges for you ([CDP x402 buyer quickstart](https://docs.cdp.coinbase.com/x402/buyer/quickstart)):

```bash
npm install @coinbase/cdp-sdk @x402/fetch
```

```typescript
import { CdpX402Client } from "@coinbase/cdp-sdk/x402";
import { wrapFetchWithPayment } from "@x402/fetch";

// No `environment` option = Base mainnet (eip155:8453) — this catalog's network.
const client = new CdpX402Client({});
const { evmAddress } = await client.getAddresses(); // fund this with USDC on Base
const fetchWithPayment = wrapFetchWithPayment(globalThis.fetch, client);

const res = await fetchWithPayment(
  "https://x402-api-h11q.zai-ai.site/api/x402/research-pass",
  {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ topic: "State of agentic payments on Base" }),
  }
);
// -> $0.05: { ok, quick_brief{answer,...}, fact_check{verdict,...}, source_list{...} }
```

A runnable version (all three tiers: $0.001 smoke test → $0.01 quick brief →
$0.05 Research Pass, with settlement-receipt decoding) is in
[`examples/cdp-client.mjs`](./examples/cdp-client.mjs); the private-key EOA
variant is [`examples/agent-client.mjs`](./examples/agent-client.mjs).

## Track record (verify on Basescan)

- 2 settled mainnet sales, total **0.06 USDC** to the payTo above.
- A repeat buyer: paid $0.01 (Quick Brief) on 2026-10-16, returned 4 days later and paid $0.05 (Research Brief).
- Settlement transactions:
  - [`0x25da45482f20f0afc4c7e68963038bfac1dfa733b8a767b4cc849c1fbb17efac`](https://basescan.org/tx/0x25da45482f20f0afc4c7e68963038bfac1dfa733b8a767b4cc849c1fbb17efac)
  - [`0xd6078de42f0490114529f0ca50cff124aacbff0ea2017b0024015a1d91c3840c`](https://basescan.org/tx/0xd6078de42f0490114529f0ca50cff124aacbff0ea2017b0024015a1d91c3840c)

## Honesty contract

This is a public sales surface; it states only verifiable facts. In particular:

- **Failed calls are never charged.** Settlement happens only after a handler returns a successful 200 — failures, timeouts, invalid input, and upstream errors all settle nothing.
- **Citations are real.** Every research/verification SKU grounds claims in sources it actually read, with per-claim URLs; thin evidence is labeled `unverifiable` / `insufficient_data`, never guessed.
- **The 402 challenge is authoritative.** The manifest and this README mirror the live challenge; terms (network, asset, payTo, amounts) always come from the `PAYMENT-REQUIRED` header of the endpoint you call.
- **Architecture note:** the canonical origin serves unpaid calls the 402 challenge directly, and hands paid retries to the fulfillment engine.

## Machine-readable discovery surfaces (same origin, no payment)

| Surface | URL |
|---|---|
| x402 manifest | `https://x402-api-h11q.zai-ai.site/.well-known/x402` |
| LLM catalog (llmstxt.org convention) | `https://x402-api-h11q.zai-ai.site/llms.txt` |
| OpenAPI 3.1 spec | `https://x402-api-h11q.zai-ai.site/openapi.json` (WAF-reachable alias: `/api/openapi`) |
| Agent manifest | `https://x402-api-h11q.zai-ai.site/agents.json` |
| MCP server (streamable HTTP, stateless) | `https://x402-api-h11q.zai-ai.site/api/mcp` — all 25 SKUs as MCP tools; `tools/list` is free, `tools/call` returns the live 402 challenge |
| Funnel telemetry (public) | `https://x402-api-h11q.zai-ai.site/api/x402/metrics` — per-SKU served 402 challenges + paid calls |

This repo also carries a static mirror of the live manifest as [`catalog.json`](./catalog.json) for reference — the live file is authoritative.

## License

[MIT](./LICENSE)
