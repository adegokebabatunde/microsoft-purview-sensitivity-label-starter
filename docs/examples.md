# Worked examples

Each example walks the decision matrix from content to label.

## Example 1 — Board deck

- **Content**: quarterly board presentation with pre-release numbers.
- **Audience**: board members and named approvers only.
- **Regulated data**: no, but severe business impact.
- **Matrix result**: `Confidential \ Finance`, encryption on.
- **Outcome**: only the Finance security group and named approvers can open it;
  Copilot will not summarize it for anyone outside that group.

## Example 2 — Partner marketing brief

- **Content**: a campaign brief intended to be shared with channel partners.
- **Audience**: external partners.
- **Regulated data**: none.
- **Matrix result**: `General` (or `Public` if fully cleared), marking only.
- **Outcome**: external collaboration is preserved; the visual footer signals
  handling without blocking sharing.

## Example 3 — HR spreadsheet with national IDs

- **Content**: an export containing employee national identifiers.
- **Audience**: HR and the data owner.
- **Regulated data**: yes.
- **Matrix result**: `Highly Confidential`, applied **automatically** via the
  sensitive-info-type rule `AL-001`.
- **Outcome**: encryption applied without relying on the user to remember;
  forwarding is restricted.

## Example 4 — Routine internal email

- **Content**: a status update to the project team.
- **Matrix result**: `General`.
- **Teaching point**: resist the urge to over-label routine mail — over-labeling
  trains users to ignore labels.

## Example 5 — Architecture design record

- **Content**: an internal design document for a customer solution.
- **Matrix result**: `Confidential`, marking only.
- **Bonus**: clean labeling here improves Copilot grounding because the document
  is correctly scoped and discoverable only to the right audience.
