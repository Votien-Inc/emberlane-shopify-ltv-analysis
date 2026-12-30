# Business questions

The owner of Emberlane Home Co. wants to **scale the business further**. The first project ([emberlane-shopify-sales-analytics](https://github.com/Votien-Inc/emberlane-shopify-sales-analytics)) showed how the business performs today. The second ([emberlane-shopify-cac-analysis](https://github.com/Votien-Inc/emberlane-shopify-cac-analysis)) worked out what a new customer costs by channel. This repository asks the other half of the question: **what is a customer worth once they've been won, and which customers are worth the most?**

## Tier 4: Customer value (LTV and retention)

| # | Question | Metric / visual | Main sources |
|---|---|---|---|
| 20 | What share of first-time buyers order again within 30, 90, 180 and 365 days? | Repeat-rate curves | orders |
| 21 | How do monthly cohorts retain and accumulate revenue over time, and are recent cohorts better or worse than early ones? | Cohort retention heatmap; cumulative revenue curves | orders |
| 22 | What is historical LTV at 3, 6, 12 and 24 months, on revenue and on contribution margin (after product cost, fulfilment, payment fees and refunds)? | LTV curves by cohort | orders, line items, products, 3PL, refunds |
| 23 | Does LTV differ by acquisition channel, first product bought, first discount code used or country? | 12-month LTV by each of these segments | everything above, plus the channel of each customer's first order |
| 24 | Do customers who start with a discount (welcome codes, Black Friday deals, influencer codes) turn out to be worth less? | LTV of buyers who used a code on their first order vs those who didn't | orders |
| 25 | What is the predicted lifetime value of current customers, and who is likely to have stopped buying? | Predicted LTV and probability of still being active (BG/NBD + Gamma-Gamma) | orders |

## Key definitions

These are working definitions. Notebook 1 and the data dictionary record the final rules.

- **New customer:** a customer's first valid order (not cancelled, not wholesale, not a test), after duplicate accounts are merged. The rules are the same as in the first two projects.
- **Cohort:** all new customers whose first order fell in the same calendar month.
- **Repeat rate within N days:** the share of new customers who placed a second valid order within N days of their first. Only customers whose first order is at least N days before the data cut-off (30 November 2026) are counted, so recent customers who have not had time to come back don't pull the rate down.
- **Contribution margin:** net revenue (net sales ex-tax, after discounts, minus refunds) plus shipping charged, minus product cost, 3PL fulfilment and postage, and payment fees (2.9% + $0.30 per online order, 2.7% at POS). Marketing spend is not deducted here; it is the CAC side of the comparison.
- **Historical LTV at N months:** the average revenue (or contribution margin) per customer from all their orders in the first N months after their first order, including the first order. Only cohorts with at least N months of history are included.
- **Predicted LTV:** expected future value per customer from a probabilistic model of how often each customer buys (BG/NBD), how much they spend (Gamma-Gamma) and how likely they are to still be active.
- **Acquisition channel:** the channel of the customer's first order (last click), exactly as defined in the CAC project.

## Covered in the follow-up repository

| Part | Focus | Questions |
|---|---|---|
| 4 | Scaling decisions: LTV:CAC, payback, incrementality tests, budget allocation, international expansion | Q26–33 |
