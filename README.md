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

*Notebook 1 is done; the rest are planned.*

| Notebook | What it does | Questions |
|---|---|---|
| [`01_clean_and_model`](notebooks/01_clean_and_model.ipynb) | Clean the Shopify exports, merge duplicate customers, credit each new customer to the channel of their first order, and work out the contribution margin of every order (net sales minus refunds, product cost, fulfilment and payment fees) | Foundation |
| `02_repeat_and_retention` | Repeat-purchase curves and monthly cohort retention | Q20, Q21 |
| `03_historical_ltv` | LTV at 3, 6, 12 and 24 months, on revenue and on contribution margin | Q22 |
| `04_ltv_by_segment` | 12-month LTV by acquisition channel, first product, first discount code and country | Q23, Q24 |
| `05_predictive_ltv` | Predicted future value and probability of still being active for each customer | Q25 |

---

## 4. Results

*To come.*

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
│   └── 01_clean_and_model.ipynb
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
