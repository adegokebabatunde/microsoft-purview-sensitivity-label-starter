# Architecture

How this taxonomy fits across Microsoft Purview, SharePoint/OneDrive, and
Microsoft 365 Copilot.

## Layers

```mermaid
flowchart TD
    A[Sensitivity Label Taxonomy<br/>(this repo)] --> B[Microsoft Purview<br/>Information Protection]
    B --> C[Labels published to users]
    C --> D[Files & Email<br/>Word/Excel/PPT/Outlook]
    C --> E[Auto-labeling service<br/>SITs + classifiers]
    B --> F[Optional container labels<br/>SharePoint sites / Teams]
    D --> G[Microsoft 365 Copilot<br/>honors label + permissions]
    F --> G
    E --> D
```

## How labels influence Copilot

- Copilot respects existing **permissions** and **label-based encryption**. A
  user who cannot open an encrypted file cannot have Copilot summarize it for
  them either.
- Clear labeling improves **grounding quality**: well-classified, well-permission
  content reduces the chance Copilot surfaces stale or over-shared material.
- Labels are the enforcement surface that your DLP and oversharing controls
  build on — which is why classification comes *before* the Copilot pilot.

## Design principles encoded here

1. **Right-sized tiers.** Five tiers balance expressiveness and adoption.
2. **Marking before encryption.** Lower tiers mark only; encryption is reserved
   for the top tiers to avoid breaking collaboration early.
3. **Monotonic priority.** Higher priority always means more restrictive.
4. **Default everything.** A fallback `General` rule means no content is left
   unlabeled.

## Integration points

- **DLP**: each label is a natural condition for a downstream DLP policy.
- **Conditional Access**: encrypted-label content pairs with device/identity
  controls for the highest tiers.
- **eDiscovery / retention**: labels provide consistent metadata for legal hold
  and lifecycle decisions.
