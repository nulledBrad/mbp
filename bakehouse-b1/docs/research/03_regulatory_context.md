# 03 Regulatory Context — bakehouse_sales

## Summary
The source tables are a public sample dataset in the Databricks `samples` catalog ([Sample datasets](https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets/)), so no regulator governs this data. If the same model ran on production data, three areas would apply: payment card data security (the transactions table has a `cardNumber` column), personal data privacy (the customers table has names, emails, phone numbers and addresses), and franchise disclosure rules. No mandatory reporting metric was found for this domain. The regulatory search budget was kept small, as the skill directs for sample datasets.

## Findings

### Payment card data (PCI DSS)
* The Payment Card Industry Data Security Standard (PCI DSS) is a global standard for how entities store, process and transmit cardholder data; cardholder data includes the primary account number (PAN), cardholder name, expiry date and service code ([Payment Card Industry Data Security Standard](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard)).
* PCI DSS has twelve requirements in six control objectives; in version 4.0.1 one requirement is "Protect stored account data" ([Payment Card Industry Data Security Standard](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard)).
* A payment card number (PAN) is the card identifier on credit, debit and similar cards ([Payment card number](https://en.wikipedia.org/wiki/Payment_card_number)).
* Implication: `sales_transactions.cardNumber` should not be exposed as a metric view dimension or in Genie answers.

### Personal data privacy
* Personal data (personally identifiable information, PII) is any information related to an identifiable person; legal definitions vary by jurisdiction ([Personal data](https://en.wikipedia.org/wiki/Personal_data)).
* The EU General Data Protection Regulation (Regulation (EU) 2016/679) governs information privacy in the EU and EEA and the transfer of personal data outside them ([General Data Protection Regulation](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)).
* The California Consumer Privacy Act (CCPA) enhances privacy rights for California residents; it was signed into law on 28 June 2018 ([California Consumer Privacy Act](https://en.wikipedia.org/wiki/California_Consumer_Privacy_Act)).
* Implication: customer names, `email_address`, `phone_number` and `address` should not be dimensions; aggregate by city, state, country or continent instead. Review text may also contain personal data.

### Franchise disclosure
* In the United States, a franchise disclosure document (FDD) is given to prospective franchisees before sale; it was revised by the Federal Trade Commission in July 2007 and rests on the FTC rule of 1979 on franchise disclosure ([Franchise disclosure document](https://en.wikipedia.org/wiki/Franchise_disclosure_document)).
* Implication: none for the metric views (inference); outlet sales figures could feed financial performance disclosures, but the dataset has no such use.

### Food safety and labeling
Not researched (search budget). No table holds food safety or labeling data, so this is out of scope.

## Relevance to the source tables
| Finding | Table / column | How it is used (measure, dimension, filter, page) |
|---|---|---|
| PCI DSS, PAN | `sales_transactions.cardNumber` | exclude from metric views and agents |
| Personal data (GDPR, CCPA) | `sales_customers.first_name`, `last_name`, `email_address`, `phone_number`, `address` | exclude; use geography columns as dimensions |
| Personal data in free text | `media_customer_reviews.review` | do not return raw text by default; aggregate counts |
| Franchise disclosure | `sales_franchises` | page context only |

## Open questions
* Owner: confirm that customer contact columns and card numbers must stay out of metric views and Genie Agents, even for sample data.
* Owner: confirm whether review text may be shown in agent answers.

## Sources
1. [Payment Card Industry Data Security Standard](https://en.wikipedia.org/wiki/Payment_Card_Industry_Data_Security_Standard) — Wikipedia
2. [Payment card number](https://en.wikipedia.org/wiki/Payment_card_number) — Wikipedia
3. [Personal data](https://en.wikipedia.org/wiki/Personal_data) — Wikipedia
4. [General Data Protection Regulation](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) — Wikipedia
5. [California Consumer Privacy Act](https://en.wikipedia.org/wiki/California_Consumer_Privacy_Act) — Wikipedia
6. [Franchise disclosure document](https://en.wikipedia.org/wiki/Franchise_disclosure_document) — Wikipedia
7. [Sample datasets](https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets/) — Databricks documentation
