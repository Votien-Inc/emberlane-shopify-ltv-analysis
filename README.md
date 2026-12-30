<h1 align="center">Emberlane Home Co.: Customer Lifetime Value Analysis</h1>

<p align="center">
<b>What is a customer worth to a direct-to-consumer home-goods brand on Shopify, how quickly do they come back, and which channels, products and offers bring the most valuable ones? <i>(Work in progress: the headline result goes here once the analysis is done.)</i></b>
</p>

<p align="center">
<code>Python</code> · <code>pandas</code> · <code>Matplotlib</code> · <code>Jupyter</code> · <code>Cohort analysis</code> · <code>Customer lifetime value</code> · <code>Retention</code> · <code>BG/NBD</code>
</p>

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

*Notebooks 1 and 2 are done; the rest are planned.*

| Notebook | What it does | Questions |
|---|---|---|
| [`01_clean_and_model`](notebooks/01_clean_and_model.ipynb) | Clean the Shopify exports, merge duplicate customers, credit each new customer to the channel of their first order, and work out the contribution margin of every order (net sales minus refunds, product cost, fulfilment and payment fees) | Foundation |
| [`02_repeat_and_retention`](notebooks/02_repeat_and_retention.ipynb) | Repeat-purchase curves and monthly cohort retention | Q20, Q21 |
| `03_historical_ltv` | LTV at 3, 6, 12 and 24 months, on revenue and on contribution margin | Q22 |
| `04_ltv_by_segment` | 12-month LTV by acquisition channel, first product, first discount code and country | Q23, Q24 |
| `05_predictive_ltv` | Predicted future value and probability of still being active for each customer | Q25 |

---

## 4. Results

*Results so far: notebook 2. Notebooks 3–5 will add lifetime value, segments and the predictive model.*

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

**Recent cohorts are worth more, because their first orders are larger.** A 2025 customer has brought in \$141.20 of net revenue by month 6, against \$129.52 for a 2023 customer (+9.0%). Almost all of the gap is in the first order (\$103.35 vs \$93.58); what customers spend after it is about the same. A 2023 customer reaches \$175.46 by month 24, close to twice their first order.

---

## 5. Recommendations

*To come.*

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
│   └── 02_repeat_and_retention.ipynb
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
