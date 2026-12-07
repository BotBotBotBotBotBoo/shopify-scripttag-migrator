---
name: shopify-2027-scripttag-migration
description: Air-gapped audit skill for Shopify's 2027 breaking platform cutoffs — Expiring OAuth Access Tokens (Jan 1 / Apr 1, 2027) and Storefront ScriptTag removal (Mar 1, 2027). Use when migrating Shopify apps or auditing storefront HTML asyncLoad scripts to Theme App Extensions (App Embeds) or Web Pixels.
---

# Shopify 2027 ScriptTag & Expiring Token Migration Skill

Use this zero-dependency offline skill to audit any Shopify app codebase or saved storefront HTML file ahead of:
- **January 1, 2027**: Public apps must adopt expiring offline OAuth access tokens (non-expiring tokens return `HTTP 403` starting **April 1, 2027**).
- **March 1, 2027**: Shopify stops injecting all `ScriptTag` scripts into online storefronts (creation/updates blocked since Oct 1, 2026).

## Step 1: Run the Offline Read-Only Auditor

```bash
python3 -B scripts/audit_shopify_2027.py --path . --json-out ./shopify_2027_audit.json
```

This zero-network Python 3 stdlib script:
1. Flags `scriptTagCreate`, `scriptTagUpdate`, REST `/script_tags.json`, `checkout.liquid`, and non-expiring `/admin/oauth/access_token` flows.
2. Parses Shopify storefront HTML `asyncLoad()` URL lists and classifies every active ScriptTag into `WEB_PIXEL_EXTENSION` (analytics/conversion tracking) or `THEME_APP_EMBED` (storefront widgets/DOM UI).

## Step 2: Migration Decision Matrix

- **Analytics / Conversion Pixels** -> Move to a **Shopify Web Pixel Extension** (`@shopify/web-pixels-extension` with `register(({ analytics }) => analytics.subscribe(...))` and Customer Privacy consent settings).
- **Storefront Widgets / DOM Scripts** -> Move to a **Theme App Extension App Embed Block** (`blocks/app-embed.liquid`, `target: "body"`).
- **Cleanup** -> Keep `scriptTags` query and `scriptTagDelete` mutation to remove obsolete ScriptTags after merchants enable the App Embed.
- **OAuth Tokens** -> Request expiring tokens (`expiring=1`) and implement `grant_type: "refresh_token"` rotation before Jan 1, 2027.

## Step 3: Multi-Store Scaffold Generation

For automated generation of `shopify.extension.toml`, `blocks/app-embed.liquid`, Web Pixel `src/index.js`, `cleanup_script_tags.graphql`, and `expiring_token_refresh.js`, see the **ShopifyShift Pro Migration CLI** and offline browser scanner listed in `README.md`.
