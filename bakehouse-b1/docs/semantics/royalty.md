---
term: Royalty
synonyms: [royalty fee, royalty payment, franchise royalty]
domain: bakehouse_sales
subdomain: franchise_network
related_terms: [Franchise, Revenue]
sources:
  - https://en.wikipedia.org/wiki/Royalty_payment
  - https://en.wikipedia.org/wiki/Franchise_fee
---

## Definition
A payment for the ongoing right to use an asset, usually a percentage of gross or net revenue or a fixed price per unit sold ([Royalty payment](https://en.wikipedia.org/wiki/Royalty_payment)). Franchise royalties are typically 5-10% of turnover ([Franchise fee](https://en.wikipedia.org/wiki/Franchise_fee)).

## Business context
The franchisor's recurring income from the network.

## Data usage
Not yet mapped: no royalty rate in the data. An estimate is `SUM(totalPrice) * royalty_rate` per `franchiseID`, with the rate as a parameter.
