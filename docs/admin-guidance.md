# Admin guidance — rollout sequence

A staged rollout that protects adoption while closing oversharing risk.

## Phase 0 — Prepare (week 0)

- Confirm licensing entitlements on Microsoft Learn for your plan.
- Identify a **pilot group** (one cooperative business unit, 20-50 users).
- Socialize the taxonomy with stakeholders; agree on display names and tooltips.

## Phase 1 — Publish in recommend mode (weeks 1-2)

- Publish `Public`, `General`, `Confidential` to the pilot group.
- Set `General` as the default label.
- Mode: **recommend** (non-mandatory). Watch for confusion and feedback.

## Phase 2 — Add finance + auto-labeling (weeks 3-4)

- Publish `Confidential \ Finance` and `Highly Confidential` to the relevant
  security groups.
- Turn on **recommended** auto-labeling rules (`AL-002`, `AL-003`).
- Enable **automatic** labeling only for the high-confidence regulated rule
  (`AL-001`) after validating false-positive rate.

## Phase 3 — Enforce + expand (weeks 5-8)

- Move pilot group to **mandatory** labeling.
- Expand publishing policy to additional business units in waves.
- Layer DLP policies that key off the published labels.

## Change-management essentials

- A one-page "which label do I pick?" cheat sheet (derive it from the decision
  matrix).
- A 15-minute enablement session per business unit.
- A clear escalation path for "this label blocked my work" feedback.

## Validation checklist

- [ ] Labels appear in Word/Excel/PowerPoint/Outlook for pilot users.
- [ ] Default label applies to new documents.
- [ ] Auto-label rule fires on a seeded test file (no real data).
- [ ] Encryption tiers restrict to the intended security groups only.
- [ ] External sharing still works for `General`/`Public`.
