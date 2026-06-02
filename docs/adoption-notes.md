# Adoption notes — driving real usage

Publishing labels is the easy 20%. Real adoption is the other 80%.

## Signals that adoption is working

- Rising share of documents with a non-default label applied.
- Falling count of `Highly Confidential` content sitting in broadly shared
  locations (the core oversharing risk Copilot exposes).
- Auto-label false-positive rate trending down as rules are tuned.
- Help-desk tickets about "wrong label blocked me" plateau then decline.

## Tactics that move the needle

1. **Lead with the cheat sheet, not the policy.** Users adopt a one-pager;
   they ignore a 12-page standard.
2. **Default well.** A sensible default label means most content is correctly
   classified with zero user effort.
3. **Make the top tiers rare.** If everything is Highly Confidential, nothing is.
4. **Close the loop on feedback.** When a label genuinely blocks legitimate
   work, fix the rule fast — that builds trust.
5. **Tie it to Copilot.** "Label well so Copilot stops surfacing the wrong file"
   is a motivation users actually feel.

## Anti-patterns to avoid

- Enforcing mandatory labeling on day one across the whole tenant.
- Encrypting collaboration content that needs external access.
- Publishing nine tiers because "we might need them."
- Treating auto-labeling rules as fire-and-forget instead of tuning them.
