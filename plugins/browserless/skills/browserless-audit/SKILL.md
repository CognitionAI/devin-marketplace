---
name: browserless-audit
description: >
  Run a Lighthouse audit on a URL with Browserless and get performance,
  accessibility, SEO and best-practices scores plus lab metrics (LCP, CLS,
  TBT, FCP, Speed Index). Use when the user asks how fast a page loads, wants
  Core Web Vitals, or wants to check a change for regressions. Triggers:
  "Lighthouse", "page speed", "Core Web Vitals", "audit this page",
  "accessibility score", "SEO check".
---

# Browserless Lighthouse audits

`browserless_performance` runs Lighthouse in a cloud browser and returns the
category scores and lab metrics inline, so there is no need to install
Lighthouse or write timing scripts.

## When

- The user wants scores or speed metrics for a public URL, or a preview
  deployment of their own site.
- Compare before and after a change by auditing both URLs with the same
  options.
- For reading page content, use `browserless-scrape` instead.

## How

Call `browserless_performance` with `url` and, when useful:

- `categories`: any of `performance`, `accessibility`, `best-practices`,
  `seo`, `pwa`. Omit for all of them. Asking only for what the user needs
  makes the audit faster.
- `device`: `mobile` (the Lighthouse default) or `desktop`.
- `budgets`: a Lighthouse performance budgets array, to check a page against
  size or timing limits.
- `profile`: audit a page behind a login with a saved profile (see
  `browserless-profiles`).

Audits take 30 to 120 seconds. Run one at a time and do not start another
audit for the same URL while one is pending. The full JSON report is saved
outside the conversation; follow the delivery instructions in the result and
read only the audits you need.

INP is not measured by a navigation audit. Use TBT as the responsiveness
signal and say so when you report it.

## Done when

The scores and the metrics the user asked about are reported with the URL,
the device, and the top issues Lighthouse flagged, in plain terms.
