# Brent Showalter

I build backend tools in Python and TypeScript. A question I keep coming back to is how you know when software can safely act on a model’s answer.

## Selected work

### Relay · When should a retry ship?

A test refund should have been $40. A retry returned $34 and passed the guard. I built Relay to trace decisions like this across 884 local model responses. On 144 held-out prompts, guided retries added three correct decisions and six accepted errors. My recommendation was to hold the rollout.

[Replay the refund](https://brentthomas248.github.io/relay/) · [Read the experiment](https://github.com/brentthomas248/relay/blob/main/docs/holdout.md) · [Inspect the source](https://github.com/brentthomas248/relay)

### Demand forecasting · From raw data to an evaluated model

An academic forecasting project with Python/PySpark feature engineering, gradient-boosted models and rolling-origin evaluation. Includes reproducible setup, baseline comparisons and documented limitations.

[Explore the project](https://github.com/brentthomas248/shotgun-demand-forecasting)

### Handrail · An interactive partnership proposal

A business proposal presented as a scroll-driven, three-dimensional paper experience. Semantic HTML keeps the terms readable, while the same content supplies the proposal notes and PDF. The repository includes the camera geometry, accessible reading paths and browser regression tests.

[Explore the proposal](https://brentthomas248.github.io/handrail-proposal/) · [Inspect the source](https://github.com/brentthomas248/handrail-proposal)

### Arms Inventory · From invoice to inventory workflow

I founded Arms Inventory and build its product for firearm dealers working with distributor invoices, purchase orders and POS exports. The workflow brings document parsing, matching and human review together around a practical operating task.

[View the product](https://armsinventory.com)

### Dance Floor Bros · A tool for making design decisions

An interactive brand studio with independently selectable color and typography directions. Built to help a business compare options in context and communicate a choice, with a plain-text handoff.

[Try the studio](https://brentthomas248.github.io/dfb-brand/studio.html) · [Inspect the source](https://github.com/brentthomas248/dfb-brand)

## Merged open-source contributions

- [BOXMEOUT-STELLA · invariant tests and accounting fixes](https://github.com/GruftNet/BOXMEOUT-STELLA/pull/44): property-based tests exposed refund and payout accounting issues; the contribution adds fixes and a CI workflow.
- [Axionvera · dashboard workflow coverage](https://github.com/Axionvera/axionvera-dashboard/pull/325): browser tests for protected access, wallet controls and offline recovery, plus route-handling regressions and documented verification.
- [Open-Stellar · browser regression testing](https://github.com/Bitcoindefi/Open-Stellar/pull/430): Playwright coverage for onboarding, navigation and admin controls, with CI integration and sidebar accessibility attributes.

These are scoped contributions to other teams’ projects. The pull requests show the implementation and review history.

I use AI tools throughout development. Requirements, review and verification remain part of the engineering work.
