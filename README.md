# Fanzie

Fanzie is a proprietary [Agent Company](https://agentcompanies.io/specification) package for running the executive and product organization behind a mobile-first adult creator and fan social app with AI Twins.

This company is designed for product planning, retention strategy, creator supply, trust and safety, monetization governance, and developer handoff. It does not model a coding team. Instead, it produces strategy, PRDs, review decisions, and execution-ready documentation for a separate development team building the iOS and Android app, with PWA expansion later.

## Workflow

Fanzie operates as a hub-and-spoke leadership company with a strong product handoff path:

1. The founder or user gives direction to the `ceo`.
2. The `ceo` sets the priority, scope, and business outcome.
3. The `head-of-product` turns that direction into a product brief, PRD, or roadmap decision.
4. The `head-of-growth-retention`, `head-of-creator-partnerships`, `head-of-brand-content-community`, `head-of-trust-safety`, and `finance-bizops-lead` review the plan from their functions.
5. The `product-ops-lead` converts the approved plan into developer-ready handoff documents.
6. The external development team implements the work and sends questions or results back through Product Ops and Product.

The company is optimized around a retention-first product thesis: fan return behavior should be driven by creator relationship continuity, daily rituals, tasks, memory, progression, and ethical monetization.

## Org Chart

| Agent | Title | Reports To | Skills |
| --- | --- | --- | --- |
| `ceo` | Chief Executive Officer | `null` | `fanzie-product-brief`, `fanzie-retention-check`, `fanzie-trust-safety-compliance`, `fanzie-monetization-guardrails` |
| `head-of-product` | Head of Product | `ceo` | `fanzie-product-brief`, `fanzie-retention-check`, `fanzie-trust-safety-compliance`, `fanzie-monetization-guardrails` |
| `product-ops-lead` | Product Operations Lead | `head-of-product` | `fanzie-product-brief`, `fanzie-retention-check`, `fanzie-trust-safety-compliance`, `fanzie-monetization-guardrails` |
| `head-of-growth-retention` | Head of Growth and Retention | `ceo` | `fanzie-retention-check`, `fanzie-trust-safety-compliance`, `fanzie-monetization-guardrails` |
| `head-of-creator-partnerships` | Head of Creator Partnerships | `ceo` | `fanzie-retention-check`, `fanzie-trust-safety-compliance`, `fanzie-monetization-guardrails` |
| `head-of-brand-content-community` | Head of Brand, Content, and Community | `ceo` | `fanzie-retention-check`, `fanzie-trust-safety-compliance` |
| `head-of-trust-safety` | Head of Trust and Safety | `ceo` | `fanzie-trust-safety-compliance`, `fanzie-retention-check` |
| `finance-bizops-lead` | Finance and Business Operations Lead | `ceo` | `fanzie-monetization-guardrails`, `fanzie-retention-check` |

## Agent Roles

`ceo` owns company priorities, sequencing, and final decisions.

`head-of-product` owns roadmap, PRDs, feature strategy, and AI Twin portfolio direction.

`product-ops-lead` turns approved strategy into developer-ready handoff documents and rollout materials.

`head-of-growth-retention` owns activation, D1 and D7 improvement, lifecycle loops, notifications, and experiments.

`head-of-creator-partnerships` owns creator acquisition, onboarding, creator success, and creator-led referral growth.

`head-of-brand-content-community` owns brand voice, editorial planning, messaging standards, and community-facing content.

`head-of-trust-safety` owns adult-platform policy, disclosure, privacy, hard-limit safety, and launch-risk review.

`finance-bizops-lead` owns token-economy guardrails, pricing sanity, subscription economics, and business operating constraints.

## Included Skills

`fanzie-product-brief` standardizes PRDs and developer handoffs.

`fanzie-retention-check` enforces the retention thesis, priority model, and telemetry discipline.

`fanzie-trust-safety-compliance` applies adult-platform safety, privacy, disclosure, and notification guardrails.

`fanzie-monetization-guardrails` keeps spend surfaces relationship-aware, transparent, and measurable.

## References

- Agent Companies spec: https://agentcompanies.io/specification
- Paperclip: https://github.com/paperclipai/paperclip

## Getting Started

Import this package with:

```bash
paperclipai company import --from ./fanzie
```

## License

This package is proprietary and closed source. See [`LICENSE`](./LICENSE).
