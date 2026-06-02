# Label priority order (publish lowest to highest)

Sensitivity label **priority** determines which label "wins" when content could
match more than one, and it drives the order labels appear to users. Publish in
ascending priority so the experience is predictable.

| Priority | Label | Why this position |
| --- | --- | --- |
| 0 | Public | Least restrictive; safe default floor |
| 1 | General | Organizational default for internal content |
| 2 | Confidential | First restricted tier (marking only) |
| 3 | Confidential \ Finance | Function-restricted with encryption |
| 4 | Highly Confidential | Most restrictive; strict need-to-know |

## Rules of thumb

1. **Never** insert a new label in the middle without reviewing downstream
   priority — it shifts every label above it.
2. Higher priority should always mean *more* restrictive, not less. Auditors and
   users both rely on this monotonic relationship.
3. Sublabels (e.g., `Confidential \ Finance`) inherit their parent's position
   in the hierarchy but get their own protection settings.
4. When in doubt, keep the **default** label (General) low so routine content is
   never accidentally over-protected.
