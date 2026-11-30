---
term: Customer Review
synonyms: [review, online review, customer feedback]
domain: bakehouse_sales
subdomain: customer_feedback
related_terms: [Review Sentiment, Franchise]
sources:
  - https://en.wikipedia.org/wiki/Customer_review
  - https://en.wikipedia.org/wiki/Voice_of_the_customer
---

## Definition
An evaluation of a product or service by someone who has purchased or experienced it ([Customer review](https://en.wikipedia.org/wiki/Customer_review)).

## Business context
Reviews are voice of the customer data: customers' expectations, preferences and dislikes, which can affect a company's reputation ([Voice of the customer](https://en.wikipedia.org/wiki/Voice_of_the_customer)).

## Data usage
`samples.bakehouse.media_customer_reviews`: one row per review (`new_id`), text in `review`, dated by `review_date`, linked to outlets by `franchiseID`. Review count = `COUNT(new_id)`.
