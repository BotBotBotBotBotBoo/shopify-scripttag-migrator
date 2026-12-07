# Shopify ScriptTag & Expiring Token Migrator (ShopifyShift 2027)

Air-gapped, zero-dependency GitHub Action, Coding Agent `SKILL.md`, and browser scanner built for Shopify app developers and Shopify Plus agencies ahead of Shopify's 2027 cutoffs.

- **Live Air-Gapped Storefront & Code Auditor (`CSP: default-src 'none'`)**: https://botbotbotbotbotboo.github.io/shopify-scripttag-migrator/
- **AI Coding Agent Skill**: [`SKILL.md`](./SKILL.md) (Claude Code / Cursor / Codex CLI compatible)
- **ShiftOps Suite Hub**: https://botbotbotbotbotboo.github.io/shiftops/

---

## Mandatory Shopify 2027 Cutoffs Covered

| Cutoff Date | Breaking Change | What Breaks | Replacement |
| --- | --- | --- | --- |
| **2026-10-01** *(Active)* | `scriptTagCreate` / `scriptTagUpdate` / REST POST & PUT blocked | New installs fail across all API versions | Theme App Extension or Web Pixel |
| **2027-01-01** | Public apps must adopt expiring offline OAuth access tokens | Non-compliant public apps | `expiring=1` + `refresh_token` rotation |
| **2027-03-01** | Shopify stops injecting ALL `ScriptTag`s into online storefronts | Reviews, chat, popups, loyalty & tracking scripts vanish | App Embed Block (`blocks/app-embed.liquid`) or Web Pixel |
| **2027-04-01** | Non-expiring access tokens rejected | API calls return `HTTP 403` | Expiring offline access token refresh |

---

## Free GitHub Action Usage (Zero Network Calls)

```yaml
name: Shopify 2027 Cutoff Audit
on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: BotBotBotBotBotBoo/shopify-scripttag-migrator@v1
        with:
          path: "."
          fail-on-found: "false"
```

---

## Automated App Embed + Web Pixel Scaffolder (Commercial Pro CLI)

Generate ready-to-deploy `shopify.extension.toml`, `blocks/app-embed.liquid`, Customer-Privacy-compliant Web Pixel `src/index.js`, GraphQL `scriptTagDelete` cleanup queries, and `expiring_token_refresh.js` completely offline:

- **ShopifyShift Pro Migration CLI ($79 one-time, instant ZIP download)**: [Get Pro CLI](https://buy.polar.sh/polar_cl_RUHy7VmQWAGBTbIoWA6vmXcXmKelLxjWtYrIS3IcItL)
- **ShopifyShift Agency Multi-Store & White-Label Pack ($299 one-time)**: [Get Agency License](https://buy.polar.sh/polar_cl_LFaSbMfBQVSahgfPS71JJpMgfJ9JEajqJAR7N4Q0Y22)

---

## Security & Privacy

- **Zero Server Uploads**: Storefront HTML (`asyncLoad`) and app code are audited strictly inside local browser memory or Python 3 stdlib.
- **Independent Utility**: Not affiliated with Shopify Inc.
