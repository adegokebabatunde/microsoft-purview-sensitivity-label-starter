# microsoft-purview-sensitivity-label-starter

A public-safe starter kit for designing and rolling out a **Microsoft Purview
sensitivity label taxonomy** that is ready for Microsoft 365 Copilot. It gives
you an opinionated default label set, a decision matrix to choose the right
label, sample auto-labeling logic, and admin rollout guidance — so you can go
from "blank tenant" to "defensible classification baseline" without starting
from scratch.

> **Status:** v1.0.0 · MIT licensed · Documentation + templates only (no secrets,
> no client data).

## Problem statement

Most organizations enable Microsoft 365 Copilot before their information
protection posture is ready. Copilot honors existing permissions and surfaces
content at machine speed, so weak or missing sensitivity labeling turns
*latent* oversharing into *visible* oversharing in week one. Teams either ship
no taxonomy at all, or an over-engineered 9-tier scheme nobody applies
consistently. This repo provides a **right-sized, five-tier starter taxonomy**
and the decision tooling to apply it.

## Audience

- Microsoft 365 / Purview administrators standing up sensitivity labels
- MSP and partner technical leads delivering Copilot-readiness work
- Security and compliance practitioners who need a defensible default
- Architects who want a baseline to customize rather than a blank page

## What is included

| Path | What it is |
| --- | --- |
| `taxonomy/sensitivity-label-taxonomy.yaml` | The default five-tier label set with scopes, markings, and protection settings |
| `taxonomy/label-decision-matrix.csv` | "If the content is X, apply label Y" decision rows |
| `taxonomy/auto-labeling-logic.yaml` | Sample auto-label / recommended-label conditions (sensitive info types) |
| `taxonomy/label-priority-order.md` | The order labels must be published in, and why order matters |
| `docs/architecture.md` | How the taxonomy maps to Purview, SharePoint, and Copilot |
| `docs/examples.md` | Worked scenarios applying the matrix to real document types |
| `docs/faq.md` | Common questions and pitfalls |
| `docs/admin-guidance.md` | Rollout sequence, pilot scoping, and change management |
| `docs/adoption-notes.md` | Driving real usage after the labels are published |
| `release-notes-v1.0.0.md` | What shipped in the first release |

## Prerequisites

- Microsoft 365 tenant with Microsoft Purview Information Protection
- A license that includes sensitivity labels (for example Microsoft 365 E3/E5
  or the equivalent compliance add-on) — confirm current entitlements on
  Microsoft Learn for your plan
- Compliance Administrator or Compliance Data Administrator role to publish labels
- A **non-production / pilot** scope to validate before tenant-wide rollout

## Quick start

1. **Read** `taxonomy/label-priority-order.md` so you publish labels in the
   correct priority order (lowest-to-highest sensitivity).
2. **Review** `taxonomy/sensitivity-label-taxonomy.yaml` and adjust display
   names, colors, and protection settings to match your organization's policy.
3. **Map your content** using `taxonomy/label-decision-matrix.csv` — start with
   the document types your business actually produces.
4. **Pilot** with a small group (see `docs/admin-guidance.md`), labels in
   *recommend* mode first, before enforcing.
5. **Tune** auto-labeling conditions in `taxonomy/auto-labeling-logic.yaml`
   against real content, then promote from *recommended* to *automatic*.
6. **Track adoption** using the signals in `docs/adoption-notes.md`.

## Repository structure

```
microsoft-purview-sensitivity-label-starter/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── .gitignore
├── release-notes-v1.0.0.md
├── taxonomy/
│   ├── sensitivity-label-taxonomy.yaml
│   ├── label-decision-matrix.csv
│   ├── auto-labeling-logic.yaml
│   └── label-priority-order.md
├── docs/
│   ├── architecture.md
│   ├── examples.md
│   ├── faq.md
│   ├── admin-guidance.md
│   └── adoption-notes.md
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
        ├── link-check.yml
        └── link-check-config.json
```

## Example scenarios

- A finance team exports a board pack — the matrix routes it to
  **Confidential \ Finance** with encryption and a "Do Not Forward"-style
  restriction.
- A marketing brief intended for partners maps to **General** with a visual
  footer but no encryption, so external collaboration still works.
- A spreadsheet containing employee national IDs triggers an **automatic**
  Highly Confidential label via the sensitive-info-type condition.

See `docs/examples.md` for the full walkthroughs.

## Customization guidance

- **Names and colors** are cosmetic — change them freely to match your brand
  and existing policy language.
- **Number of tiers**: five is a deliberate default. Collapsing to four is fine;
  going beyond six usually hurts adoption.
- **Protection settings**: start permissive (marking only), then layer in
  encryption for the top one or two tiers once users are comfortable.
- **Auto-labeling**: treat every condition in `auto-labeling-logic.yaml` as a
  hypothesis to validate against *your* content before enforcing.

## Limitations and assumptions

- This is a **design starter**, not a deployment script. It intentionally ships
  templates and logic rather than tenant-mutating automation, so you review
  every change before applying it.
- Licensing entitlements change — always confirm against current Microsoft Learn
  documentation for your plan.
- Sensitive information types and exact protection capabilities vary by region
  and license; validate in a pilot tenant.

## Roadmap / future enhancements

- Optional PowerShell publishing snippet (idempotent, dry-run first)
- Container-label (SharePoint site / Teams) companion taxonomy
- Mapping from labels to DLP policy starting points
- Localized (French/English) display-name variants

## Related content

- Companion long-form article: "Sensitivity labels for AI — the migration path
  teams keep getting wrong"
- Companion repo: `ai-policy-to-m365-controls-matrix`
- Companion checklist: oversharing risk review before enabling Copilot

## MVP contribution relevance

This repository is a reusable, public artifact in the **Microsoft 365 Apps &
Services** and **Security** categories. It converts real information-protection
delivery experience into a community asset that other practitioners can adopt,
fork, and cite — directly supporting advocacy (driving adoption of Purview) and
community health (lowering the barrier to a defensible Copilot baseline).
