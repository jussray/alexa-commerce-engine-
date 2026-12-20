# Alexa Commerce Engine / Shopping Compass

## Current evidence snapshot — 2026-12-20

**Application-code commit audited:** `294a85606a5b0760985a0aa43a19c1d307287723`. This README status addition is documentation-only.

The exact-main `verify` workflow passed. The repository's MCP server, judge simulator and classic Alexa adapter are separate runtime targets. **No current live MCP endpoint or deployed Lambda is established by this source/CI result.** The Amazon cart handoff prepares a bounded handoff; it does not claim a cart purchase or commission. Commission requires its own qualifying purchase and Associates earnings receipt.


Shopping Compass is a multi-category Alexa+ commerce engine built around a self-hosted Model Context Protocol server. It helps a shopper describe what they need, ranks local catalog options against explicit constraints, shows what matched and what did not, and prepares a truthful Amazon handoff without pretending a cart action, purchase, or commission already happened.

## Alexa+ hackathon path

The primary hackathon runtime is the MCP server at `/mcp`.

- MCP: Streamable HTTP via the official Model Context Protocol TypeScript server packages.
- Compatibility target: MCP `2025-11-25` or later.
- Judge simulator: `/` or `/simulator`.
- Health/proof endpoint: `/health`.
- Existing classic Alexa Shopping Kit skill code remains in `src/index.js` as a secondary adapter, not as the Alexa+ eligibility claim.

## Deployment authority and recovery

The Node.js MCP server and classic Alexa Lambda package are distinct runtime targets. CI proves source and packaging, not a live MCP endpoint or a deployed Lambda. Cloudflare Workers is not an approved replacement runtime; do not invent a Wrangler entrypoint or configuration to satisfy an unrelated provider check.

Provider reconciliation receipt (2026-12-04 UTC): the previously failing Cloudflare build lane was configured to exclude ordinary file changes, disable previews, and use version upload rather than automatic production promotion. Provider readback confirmed the existing active Worker version and repository connection were unchanged. The provider auto-build flag remained enabled, so exceptional builds may still occur. Existing previews stopped appearing in the list; recoverability was not verified.

Before release, re-observe the current provider configuration and exact-head checks. Treat old Cloudflare failures as historical evidence, not a successful build or an application regression. Require runtime-specific proof for the MCP service and Lambda independently. Do not re-enable automatic Worker promotion without explicit approval and a reviewed compatible runtime.

Rollback of the provider configuration requires separate approval: restore the recorded prior path exclusions (empty), deploy command (`npx wrangler deploy`), and preview enablement only after validating the resulting deployment risk. No resources, credentials, or routes should be deleted or altered as part of this rollback.

## Run locally

```bash
npm install
npm run verify
npm start
```

Then open `http://127.0.0.1:3000/`.

For browser proof:

```bash
npx playwright install chromium
npm run test:e2e
```

## MCP tools

- `list_categories` — lists the supported shopping categories.
- `recommend_product` — ranks products from category, budget, priority, and household context and returns matched/unmatched criteria.
- `prepare_amazon_cart_handoff` — requires explicit confirmation, validates the recommendation, and prepares a handoff boundary without claiming the purchase was executed.

## Current seed categories

- Wireless earbuds
- Air fryers
- Robot vacuums
- Resistance bands
- LED strip lights
- Tumblers / water bottles

The catalog is data-driven, so adding a category extends `src/catalog.js` instead of creating another skill architecture.

## Money truth

`invocation -> qualifier flow -> recommendation -> confirmed handoff -> Amazon cart surface -> qualifying purchase -> commission receipt`

Only the final Associates earnings/reporting receipt proves revenue. Source green, MCP green, a prepared handoff, an Amazon cart result, and even a purchase are not individually treated as proof of commission.

## Verification

CI verifies:

1. syntax and unit tests,
2. MCP `2025-11-25` initialization and tool calls,
3. production dependency audit,
4. Playwright judge journey through the browser simulator,
5. leak-free classic Alexa Lambda packaging and fresh-unzip runtime smoke.

See `docs/HACKATHON_SUBMISSION.md` for the judge flow and submission language, and `docs/audits/2026-09-23-hackathon-launch-audit.md` for the continuity receipt.
