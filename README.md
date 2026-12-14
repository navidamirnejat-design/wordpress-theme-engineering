# WordPress Theme Engineering

Build, audit, package, and sell production WordPress themes — classic, block, hybrid, Elementor, and WooCommerce.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** قالب وردپرس از صفر تا انتشار: معماری، بلوک‌ها، ووکامرس، RTL، تست، بسته‌بندی و فروش.

## Why this exists

A theme is a product with a lifecycle: discovery → architecture → build → QA → package → sell → support → update. AI can compress the build, but it cannot skip the architecture, the security review, the compatibility matrix, or the support debt. This skill is the operating system for doing all of it properly.

## When to use it

- Building a new WordPress theme from a brief, a Figma file, a demo site, or a marketplace category.
- Converting a static HTML template into a WordPress theme.
- Adding WooCommerce, Elementor, LMS, booking, real-estate, or multi-vendor features.
- Auditing an existing theme for security, performance, accessibility, code quality, or marketplace acceptance.
- Packaging a theme for RastChin (rtl-theme.com), Zhaket, WordPress.org, ThemeForest, or a direct store.
- Creating a demo importer, theme options panel, companion plugin, or update mechanism.
- Persian/RTL localization: fonts, Shamsi dates, SMS OTP, Iranian gateways, invoice, wallet, Shahkar.

## What it covers

- Non-negotiables
- Phase 0 — Intake (ask only what you cannot infer)
- Phase 1 — Architecture decision
- Phase 2 — Scaffold
- Phase 3 — Implementation slices
- Phase 4 — QA gates
- Phase 5 — Package & release
- Phase 6 — Support & iteration
- AI workflow rules
- Anti-patterns

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Product spec, architecture, demo map, and QA report exist in `docs/`.
- [ ] `phpcs` (WordPress + Extra + Docs + PHPCompatibility) clean.
- [ ] Theme Check: no required errors.
- [ ] Zero PHP notices/warnings/deprecations with `WP_DEBUG`.
- [ ] Zero JS console errors; no 404 assets.
- [ ] Theme Unit Test Data passes; long titles, empty archives, nested comments, pagination.
- [ ] WooCommerce flows pass with HPOS on/off and block/shortcode checkout.
- [ ] Elementor widgets register, render, and load assets only when used.
- [ ] Demo importer is idempotent and reversible.
- [ ] RTL + Persian fonts + Shamsi dates + Persian numerals pass.
- [ ] Lighthouse mobile ≥ 90; LCP ≤ 2.5s; CLS ≤ 0.1; INP ≤ 200ms.
- [ ] axe/WAVE: no serious/critical issues; keyboard and screen-reader pass.
- [ ] Every form/AJAX/REST endpoint has nonce + capability + sanitization + escaping.
- [ ] No remote calls, tracking, or bundled plugins without consent.
- [ ] Zip installs cleanly on a fresh site; demo imports; shop checkout works.
- [ ] readme, changelog, license, screenshot, and docs are complete.
- [ ] Support policy and SLA are written and priced.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/wordpress-theme-engineering.git ~/.agents/skills/wordpress-theme-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/wordpress-theme-engineering.git ~/.claude/skills/wordpress-theme-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/wordpress-theme-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- برای راست‌چین یک قالب فروشگاهی وردپرس بساز
- این قالب وردپرس را از نظر امنیت، سرعت و استانداردهای وردپرس بررسی کن
- می‌خوام قالبم را برای ژاکت بسته‌بندی و منتشر کنم

Or name it explicitly: *"Use the `wordpress-theme-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`wordpress-plugin-engineering`](https://github.com/navidamirnejat-design/wordpress-plugin-engineering) — WordPress Plugin Engineering
- [`html-template-engineering`](https://github.com/navidamirnejat-design/html-template-engineering) — HTML Template Engineering
- [`marketplace-script-engineering`](https://github.com/navidamirnejat-design/marketplace-script-engineering) — Marketplace Script Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
