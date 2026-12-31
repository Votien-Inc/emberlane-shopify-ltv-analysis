<h1 align="center">Emberlane Home Co.: Customer Lifetime Value Analysis</h1>

<p align="center">
<img src="reports/figures/q22_ltv_curve.png" width="900" alt="Revenue and margin lifetime value per new customer over 36 months">
</p>

<p align="center">
<b>What a customer is worth to a direct-to-consumer home-goods brand on Shopify (46.8K customers, Dec 2022 – Nov 2026). A new customer leaves $75 of contribution margin in their first year and $86 in two; only 36% order again within a year, but they deliver 59% of first-year margin. Pop-up and referral customers are worth the most, discounts mostly cost margin on the first order, and 64% of past customers have probably stopped buying.</b>
</p>

<p align="center">
<code>Python</code> · <code>pandas</code> · <code>Matplotlib</code> · <code>Jupyter</code> · <code>Cohort analysis</code> · <code>Customer lifetime value</code> · <code>Retention</code> · <code>SciPy</code> · <code>BG/NBD</code> · <code>Gamma-Gamma</code>
</p>

---

## In 30 seconds: question → insight → action

| Business question | What the data shows | Recommended action |
|---|---|---|
| Do first-time buyers come back? | **35.8% order again within a year**, 43.5% within two. The second order is the hardest to win: 36% of buyers place one within a year, but 47% of two-time buyers place a third. | Build the post-purchase journey around winning the second order. |
| What is a customer worth? | **\$75 of contribution margin in the first year and \$86 in two** (\$152 and \$174 of revenue). Product cost and fulfilment take about half of every revenue dollar. | Judge acquisition cost against margin LTV, which is half the revenue figure. |
| Which customers are worth the most? | Pop-up (\$93), referral (\$89) and Google brand-search (\$96) customers lead; TikTok, influencer and affiliate customers are worth \$58–59. Overseas customers are worth \$27–53 against \$80 in the US. | Grow pop-ups and referrals; review overseas shipping prices. |
| Do discounts attract worse customers? | Code starters are worth **18% less**, but 72% of the gap is the discounted first order. Influencer and affiliate code starters are the exception: they come back much less. | Keep welcome codes; pay partners on repeat customers, not first orders. |
| Who has stopped buying? | **64% of past customers have probably lapsed.** The 36% likely still active hold 76% of next year's predicted margin; 1,959 former high-value buyers are lapsed. | Run a win-back campaign for lapsed high-value buyers. |

---

## 1. The problem

> *"We know what a new customer costs us. What we don't know is what they're worth. How many come back, how quickly, and how much do they spend over time? Are the cheap customers also the good ones, or do discounts and some channels bring in people who buy once and disappear?"*

This is the third project in a series on Emberlane Home Co. The first, [emberlane-shopify-sales-analytics](https://github.com/Votien-Inc/emberlane-shopify-sales-analytics), built a dashboard showing how the business performs. The second, [emberlane-shopify-cac-analysis](https://github.com/Votien-Inc/emberlane-shopify-cac-analysis), worked out what a new customer costs by channel. This one answers six questions about **customer value** (Q20–25): repeat rates, cohort retention, historical lifetime value on revenue and on contribution margin, how value differs by channel, product, discount and country, and predicted future value.

The questions, definitions and data sources are in [docs/business_questions.md](docs/business_questions.md).

---

## 2. The data

| | |
|---|---|
| **Source** | Shopify orders, line items, products, refunds and customers, two 3PL warehouses' invoices and monthly FX rates (a synthetic dataset; see the [disclaimer](#data-disclaimer)) |
| **Time range** | December 2022 – November 2026 (4 years); every customer's first order is inside the data |
| **Markets** | US, Canada, UK and Australia, converted to USD and shown without sales tax |
| **After cleaning** | 81,740 valid orders · 46,805 new customers · $7.81M net revenue · $3.94M contribution margin |

Column definitions are in the [data dictionary](docs/data_dictionary.md).

---

## 3. Approach

| Notebook | What it does | Questions |
|---|---|---|
| [`01_clean_and_model`](notebooks/01_clean_and_model.ipynb) | Clean the Shopify exports, merge duplicate customers, credit each new customer to the channel of their first order, and work out the contribution margin of every order (net sales minus refunds, product cost, fulfilment and payment fees) | Foundation |
| [`02_repeat_and_retention`](notebooks/02_repeat_and_retention.ipynb) | Repeat-purchase curves and monthly cohort retention | Q20, Q21 |
| [`03_historical_ltv`](notebooks/03_historical_ltv.ipynb) | LTV at 3, 6, 12 and 24 months, on revenue and on contribution margin | Q22 |
| [`04_ltv_by_segment`](notebooks/04_ltv_by_segment.ipynb) | 12-month LTV by acquisition channel, first product, first discount code and country | Q23, Q24 |
| [`05_predictive_ltv`](notebooks/05_predictive_ltv.ipynb) | Predicted future value and probability of still being active for each customer | Q25 |

---

## 4. Results

### Repeat purchases and retention · [notebook 2](notebooks/02_repeat_and_retention.ipynb)

#### 1. About a third of first-time buyers order again within a year (Q20)

![Repeat curve](reports/figures/q20_repeat_curve.png)

**6.5%** of new customers order again within 30 days, **16.6%** within 90, **25.9%** within 180 and **35.8%** within 365. Within two years it reaches 43.5%, so most first-time buyers never come back. Among those who do return within two years, the median wait for the second order is 130 days.

#### 2. The second order is the hardest to win (Q20)

![Next-order ladder](reports/figures/q20_next_order_ladder.png)

The chance of another order within a year rises with every order: **35.8%** after the first, 47.0% after the second, 54.4% after the third and 64.4% after the fifth. Getting a first-time buyer to order a second time is the biggest lever on lifetime value.

<details>
<summary>Does it matter when customers first bought?</summary>

No. The 365-day repeat rate is 35.5–36.4% for every cohort year from 2022 to 2025, and 34.1–36.8% across calendar months. November and December buyers (36.7% and 36.8%) return as often as anyone, so holiday shoppers are not one-off gift buyers.
</details>

#### 3. Every cohort fades the same way, and newer ones are worth more (Q21)

![Cohort retention](reports/figures/q21_cohort_retention.png)

Each quarter's new customers follow the same curve: about 6–8% order in the month after their first order, 3–5% in month 6 and about 2% in month 24. The 90-day repeat rate is 16.2–17.2% for every cohort year, so **recent customers are no less loyal than early ones**.

![Cumulative revenue](reports/figures/q21_cumulative_revenue.png)

**Recent cohorts are worth more, because their first orders are larger.** A 2025 customer has brought in \$136.75 of net revenue by month 6, against \$125.59 for a 2023 customer (+8.9%). Almost all of the gap is in the first order (\$103.35 vs \$93.58); what customers spend after it is about the same. A 2023 customer reaches \$173.54 by month 24, close to twice their first order.

### Historical lifetime value · [notebook 3](notebooks/03_historical_ltv.ipynb)

#### 4. A new customer earns \$75 of margin in their first year and \$86 in two (Q22)

![LTV curve](reports/figures/q22_ltv_curve.png)

| Months after first order | Customers observed | Orders per customer | Revenue LTV | Margin LTV |
|---|---|---|---|---|
| 3 | 43,054 | 1.20 | \$116.66 | \$57.91 |
| 6 | 39,734 | 1.36 | \$130.75 | \$65.00 |
| 12 | 33,135 | 1.60 | \$151.68 | \$75.33 |
| 24 | 19,822 | 1.89 | \$173.90 | \$85.66 |

Each horizon counts only customers who have been around that long, so recent buyers don't drag the average down. Margin LTV is 49.3–49.7% of revenue LTV at every horizon. Revenue LTV is 1.56x the first order after a year and 1.86x after two.

#### 5. Product cost and fulfilment take most of what a customer spends (Q22)

![LTV bridge](reports/figures/q22_ltv_bridge.png)

Of \$158.70 in first-year net sales per customer, product cost takes \$54.38 (34.3%) and fulfilment \$24.39 (15.4%); refunds and payment fees take another \$12.70, and shipping charged adds back \$8.09. Repeat orders keep a little more (51.4% of revenue vs 49.7% for first orders) because they carry half the discount.

#### 6. 2025's customers are the most valuable yet, and value is concentrated (Q22)

![LTV by cohort](reports/figures/q22_ltv_by_cohort.png)

12-month margin LTV is \$80.85–82.03 for the 2025 Q1–Q3 cohorts, against \$69.69–76.04 for every quarter before.

![LTV concentration](reports/figures/q22_ltv_concentration.png)

The top 10% of customers earn 36.1% of first-year margin and the top 20% earn 55.5%. The 35.8% who order again within a year deliver 59.4% of it (\$125.11 each vs \$47.59 for one-time buyers). At the other end, 4.5% of customers lose money in their first year, 83% of them because of refunds.

### Lifetime value by segment · [notebook 4](notebooks/04_ltv_by_segment.ipynb)

#### 7. Pop-up and referral customers are worth the most; TikTok, influencer and affiliate the least (Q23)

![LTV by channel](reports/figures/q23_ltv_by_channel.png)

12-month margin LTV ranges from \$93.20 (pop-ups) and \$89.33 (referrals) down to \$59.32 (TikTok Ads), \$58.10 (influencers) and \$57.91 (affiliates). The gap opens after the first order: 20.3% of TikTok customers order again within a year, against 45.6% of referred customers. Google brand-search customers are the most valuable paid segment (\$96.24).

#### 8. The first product sets the first order, not loyalty (Q23)

![LTV by first product](reports/figures/q23_ltv_by_first_product.png)

Bedding starters are worth \$140.35, almost twice the average, because their first order is large; candle starters are worth \$57.34. After the first order every category adds about the same (\$27–28) and the same share order again (35–37%).

#### 9. Overseas customers are just as loyal but keep far less margin (Q23)

![LTV by country](reports/figures/q23_ltv_by_country.png)

US customers are worth \$80.42 in their first year; Canadian \$52.68, Australian \$38.24 and British \$27.06. They order again as often as US customers, but fulfilment costs about \$29 per order abroad against \$13 in the US, and UK and Australian revenue is lower once VAT/GST is removed.

#### 10. Discount starters are worth 18% less, mostly because of the first order (Q24)

![LTV by first discount](reports/figures/q24_ltv_by_first_discount.png)

Customers whose first order used a code are worth \$66.25 in 12 months, against \$80.66 for full-price starters. 72% of the gap is the discounted, smaller first order. Holding channel, product, country and cohort year fixed, code starters earn only \$2.13 less after their first order, so **discounts mostly cost money up front rather than attracting worse customers**. The exception is influencer and affiliate codes, whose starters come back much less (27–29% order again vs 37%).

<details>
<summary>By code type</summary>

| First-order code | Customers | 12-month margin LTV | Ordered again |
|---|---|---|---|
| Pop-up | 232 | \$85.24 | 39.2% |
| No code | 20,870 | \$80.66 | 36.8% |
| Welcome | 7,610 | \$70.05 | 35.7% |
| Seasonal sale | 911 | \$63.42 | 35.8% |
| Black Friday | 612 | \$62.64 | 36.8% |
| Affiliate | 657 | \$57.55 | 26.8% |
| Influencer | 2,234 | \$56.16 | 28.5% |

The gap persists at 24 months (\$77.87 vs \$90.30).
</details>

### Predicted lifetime value · [notebook 5](notebooks/05_predictive_ltv.ipynb)

#### 11. A tested model forecasts each customer's future purchases (Q25)

Each customer's future purchases are forecast with an **MBG/NBD** model and their order values with a **Gamma-Gamma** model, both written out in `scipy` (the usual `lifetimes` package no longer runs on current pandas). Fitted only on data to November 2025, the model predicted 9,907 purchases for the following year against 9,376 actual (+5.7%), and the customers it ranked highest really did spend the most.

![Hold-out test](reports/figures/q25_holdout_test.png)

<details>
<summary>Hold-out ranking and model choice</summary>

![Hold-out ranking](reports/figures/q25_holdout_ranking.png)

MBG/NBD fits better than the standard BG/NBD (log-likelihood −113,095 vs −113,269; hold-out error +5.7% vs +10.1%). BG/NBD also treats every one-time buyer as certain to be active, which cannot be right when two-thirds never return. The Gamma-Gamma model predicted hold-out order values within 3.4%.
</details>

#### 12. Most past customers have probably stopped buying; the active third hold most of the future value (Q25)

![Value by probability of being active](reports/figures/q25_value_by_p_alive.png)

**64.0% of customers (29,978) have under a 30% chance of still being active.** The 36.0% above it hold 75.6% of next year's predicted margin. From 30 November 2026, the current customers are expected to bring \$554K of contribution margin in the next 12 months and \$1.13M over three years.

![Probability of being active](reports/figures/q25_p_alive_curves.png)

Frequent buyers are the most likely to be active, but a long silence is a strong warning: a customer with 8 orders drops below 30% after about 35 weeks without ordering, one with 2 orders after about 60. **1,959 former high-value repeat buyers** (\$294 of past margin each on average) are probably lapsed, with a median of 84 weeks since their last order.

---

## 5. Recommendations

1. **Make the second order the retention priority.** Two-thirds of first-time buyers never return, but each order after the second comes more easily. Aim post-purchase emails and offers at the first few months: half of second orders arrive within about four (median 130 days).
2. **Set acquisition targets on margin, not revenue.** A customer leaves \$75 of contribution margin in their first year, not \$152 of revenue. That margin, not revenue, is what pays back what they cost to win.
3. **Grow the channels that bring loyal customers.** Pop-up and referral customers are worth over \$89 in their first year, and 42–46% order again. A formal referral programme and more pop-ups play to that.
4. **Pay influencers and affiliates for customers who come back.** Their customers are worth about 23% less than average and rarely return. Tie fees or commissions to second orders, or to 90-day revenue.
5. **Keep welcome codes, but count their cost.** Discount starters behave almost like full-price customers after their first order; the code mostly costs margin up front. Test smaller welcome discounts rather than dropping them.
6. **Fix overseas economics before expanding abroad.** Overseas customers order again as often as US customers but earn 34–66% less margin: fulfilment costs about \$29 per order against \$13, and UK and Australian prices include VAT/GST. Review international shipping prices and free-shipping thresholds.
7. **Lean into bedding as a first purchase.** Bedding starters are worth almost twice the average because their first order is large, and they return as often as anyone else. Feature bedding in acquisition campaigns.
8. **Run a win-back campaign for lapsed high-value buyers, and watch for silence.** 1,959 former repeat buyers worth \$294 each in past margin have probably stopped buying. For active customers, trigger outreach once their chance of being active drops (about 35 weeks of silence for frequent buyers, 60 for occasional ones).

### Limitations

- **History is not cause.** Segment differences show which customers have been worth more, not that changing the channel or offer will produce the same value. Testing (for example a smaller welcome discount for half of new visitors) is the way to confirm it.
- **The forecasts assume business as usual.** The models ignore seasonality and marketing, assume a customer's buying rate and order value are steady while they are active, and are undiscounted. They ran 6–8% high in the hold-out year.
- **Value, not profitability.** Lifetime value here is not set against acquisition cost. LTV:CAC and payback by channel are the subject of the next project.
- **Synthetic dataset.** The figures demonstrate the method and its business use, not results for a real store.

---

## 6. How to run

**Requirements:** Python 3.10+

```bash
git clone https://github.com/Votien-Inc/emberlane-shopify-ltv-analysis.git
cd emberlane-shopify-ltv-analysis
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab
```

Run the notebooks in `notebooks/` in order. The notebooks use paths relative to `notebooks/`, so open them from inside the repository. Notebook 1 rebuilds `data/processed/`.

### Repository structure

```
emberlane-shopify-ltv-analysis/
├── data/
│   ├── raw/            # 13 source exports (Shopify, ad platforms, GA4, 3PLs, FX, finance)
│   └── processed/      # Cleaned tables (created by the notebooks, not committed)
├── notebooks/
│   ├── 01_clean_and_model.ipynb
│   ├── 02_repeat_and_retention.ipynb
│   ├── 03_historical_ltv.ipynb
│   ├── 04_ltv_by_segment.ipynb
│   └── 05_predictive_ltv.ipynb
├── docs/
│   ├── business_questions.md
│   └── data_dictionary.md
├── reports/
│   └── figures/        # Charts used in this README
├── requirements.txt
└── README.md
```

---

### Data disclaimer

This project uses a **synthetic dataset**. Emberlane Home Co., its customers and its transactions are not real and do not represent any actual business. All names, emails and phone numbers are made up. The data was built to behave like real platform exports, including their data-quality problems. Figures are in US dollars (USD).

---

I can do the same for your business: *turn your Shopify order history into retention curves and customer lifetime value, show which channels, products and offers bring your most valuable customers, and flag who is about to stop buying.*

Invite to work on [Upwork](https://www.upwork.com/freelancers/uv23o9) · Reach out on [LinkedIn](https://www.linkedin.com/in/vince-okumu23/) · Or send me an email at vinny.otieno23@gmail.com

**Vincent Okumu** · Data Analyst

*Open to freelance Python, marketing analytics and e-commerce analytics work.*
