# KarobarSaathi Cash Flow Calculator

Free standalone monthly cash-flow calculator for Indian small businesses.

## What's included
- `tool/index.html` — single-file tool, no dependencies, works fully offline.
- `wp-plugin/karobarsaathi-cash-flow-calculator/` — WordPress plugin, shortcode `[ks-cash-flow-calculator]`.
- `tests.md` — manual test cases.

## Features
- Opening balance + monthly inflows/outflows for 3, 6, or 12 months
- Running balance and net cash flow per month
- Optional monthly growth % projection on inflows
- Negative-balance and low-balance warnings
- Hindi + English labels, mobile-first UI

## Usage
- **Standalone:** open `tool/index.html` in any browser.
- **WordPress:** copy the plugin folder into `wp-content/plugins/`, activate, add `[ks-cash-flow-calculator]` to any page/post.

## Privacy
All calculations run in the browser (vanilla HTML/JS). No data is sent to any server, no cookies, no tracking, no external APIs or CDNs.
