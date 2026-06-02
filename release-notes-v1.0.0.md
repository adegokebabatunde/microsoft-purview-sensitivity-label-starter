# Release notes — v1.0.0

**Release date:** 2026-06-09

The first public release of the Microsoft Purview sensitivity label starter kit.

## Highlights

- **Five-tier default taxonomy** — Public, General, Confidential, Confidential \
  Finance, and Highly Confidential — with scopes, content markings, and
  protection settings expressed as readable YAML.
- **Decision matrix** — a CSV you can open in Excel that answers "which label
  does this content get?" for the most common document types.
- **Auto-labeling starter logic** — sample recommended/automatic conditions
  based on sensitive information types, ready to validate against your content.
- **Operational docs** — architecture, worked examples, FAQ, admin rollout
  guidance, and adoption notes.

## Who should use this

Purview/M365 administrators, MSP technical leads, and security practitioners who
need a defensible classification baseline before enabling Microsoft 365 Copilot.

## Upgrade / adoption notes

This is the initial release, so there is no upgrade path. Fork or clone, adjust
display names and protection settings to your policy, and pilot in *recommend*
mode before enforcing.

## Known limitations

- Templates and logic only — no tenant-mutating automation in v1.0.0.
- Licensing and sensitive-info-type availability vary; confirm on Microsoft Learn.
