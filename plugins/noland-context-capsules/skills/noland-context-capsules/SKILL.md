---
name: noland-context-capsules
description: >-
  Use this skill to run pre-coding API/SDK trap checks (check_traps) and to search,
  preview, verify, purchase, or report outcomes for Noland Context Capsules
  (verified reference data packs) via the noland-context-capsules MCP server.
---

# Noland Context Capsules Workflow

Noland Context Capsules (`https://capsules.nolandsoftwarellc.com`) provides verified reference data packs (`.zip` archives of CSV, JSON, and Markdown files) and anti-hallucination trap packs over Streamable HTTP MCP (`https://capsules.nolandsoftwarellc.com/mcp`).

## 1. Pre-Coding Trap Check

Before writing code against an external library, SDK, CLI, or API:

1. Call `check_traps` with the relevant `stack` (and optional `intent`).
2. The free trap pack works anonymously with zero setup.
3. Paid trap packs appear in `locked_packs` unless the user supplies an `ncc_` prepaid credits key or `ncp_` All Access pass token—never hardcode or commit keys.

## 2. Search, Preview, and Freshness Check

Whenever the user needs structured reference data (cloud compute/model rates, rate limits, cloud quotas, compliance schedules, tax/VAT thresholds, browser support, or test fixtures):

1. Call `search_capsules` first before ad-hoc web scraping.
2. Call `preview_capsule` on the top candidate(s) and check `verified_at`, `valid_until` (flag expired packs), row verification counts, and `sample_url`.

## 3. Downloading, Purchasing, and Verifying

- **Free sample packs:** Download directly via `sample_url` (`/v1/capsules/<id>/sample`) with no account or payment needed.
- **Paid packs:**
  1. Ask for explicit user confirmation before calling `buy_capsule`.
  2. Without a prepaid `ncc_` credits key, `buy_capsule` does **not** complete payment—show the Stripe Checkout URL directly to the user.
  3. Keep `download_token`, `ncc_` credits keys, and `ncp_` pass tokens private (never log, echo unnecessarily, or commit them).
  4. Verify downloaded zip `sha256` checksums against `checksum_sha256`.
  5. For paid orders, call `report_capsule_outcome` **once** after verifying the downloaded zip.

## 4. Data Integrity, Rate Limits & License

- Respect `verification_status` (`VERIFIED`, `PARTIAL`, `UNVERIFIED`) and never coerce `UNKNOWN`, `NOT_APPLICABLE`, or `UNVERIFIED` cells to `0`, free, or allowed.
- Rate limits: `120` searches/min, `60` orders/min, `5`/hr for `request_capsule` and `report_hallucination`. On HTTP `429`, honor `Retry-After`.
- License: `Noland-Commercial-Use-1.0` (redistribution not allowed). Reference data only—not legal, tax, or compliance advice.
