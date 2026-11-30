---
term: Review Sentiment
synonyms: [sentiment, opinion, customer sentiment]
domain: bakehouse_sales
subdomain: customer_feedback
related_terms: [Customer Review]
sources:
  - https://en.wikipedia.org/wiki/Sentiment_analysis
---

## Definition
The affective state expressed in a review, identified by sentiment analysis (opinion mining), which is widely applied to reviews and survey responses ([Sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis)).

## Business context
Turns free-text reviews into a comparable signal per franchise and period.

## Data usage
Not yet mapped: no sentiment column. Needs a classification step over `samples.bakehouse.media_customer_reviews.review` (for example an AI function); then positive share = positive reviews / classified reviews.
