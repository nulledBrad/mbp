---
term: Share
synonyms: [percentage, proportion, fraction, rate, share of total]
domain: bakehouse_sales
subdomain: sales
related_terms: [Revenue, Approved Supplier, Franchise, Customer]
sources:
  - https://en.wikipedia.org/wiki/Percentage
---

## Definition
A share (or percentage) is a part divided by its whole, stored as a 0-1 fraction. A [percentage](https://en.wikipedia.org/wiki/Percentage) is the same number shown with a percent sign: 0.25 is shown as 25%.

## Business context
Used for questions such as "what share of revenue comes from franchises with a known supplier" or "what share of registered customers made a purchase". These questions often combine two metric views (a numerator from one view, a denominator from another), so no single measure computes them.

## Data usage
Compute a share as `numerator / denominator` (use `try_divide` for a zero denominator) and return the 0-1 fraction. Format it as a percentage for display; never multiply by 100. Ratio measures with a percentage format in the metric views (Supplier Coverage Rate, Approved Supplier Share and the customer shares) already return 0-1 fractions: use the measure instead of rebuilding the ratio.
