# 🖱️ Driving Omnichannel Conversion Through Clickstream Intelligence

![Python](https://img.shields.io/badge/python-pandas%20%7C%20scikit--learn-blue)
![Stats](https://img.shields.io/badge/stats-ANOVA%20%7C%20Tukey%20HSD%20%7C%20Chi--squared-green)
![ML](https://img.shields.io/badge/ML-Logistic%20Regression%20%7C%20K--Means-orange)
![Published](https://img.shields.io/badge/published%20in-VentureHQ-black)

**[📝 Medium case study (published in VentureHQ)](https://medium.com/venturehq/driving-omnichannel-conversion-through-clickstream-intelligence-3b2e63ded83d)** · **[🌐 Portfolio](https://alijrizvi.github.io)**

Decision science on **165,000+ clicks** from an online maternity-clothing store: which pages, products, prices and photo placements drive engagement, tested with statistics and modeled with ML.

---

## 1. The Business Problem

An online store selling clothing for pregnant women spends money on **layout, product photos and pricing**, but doesn't know which of those choices actually change shopper behaviour. Marketing and merchandising want to know:

1. **Which categories and price ranges drive engagement?**
2. **Does where a product photo sits on the page change clicks?**
3. **Do shoppers behave differently by country?**
4. **What separates a high-engagement session from a bounce?**

## 2. What It Does (30 seconds)

1. **Prepares and explores** five months of clickstream (April–August 2008).
2. **Tests** whether spending and engagement differ across groups (**ANOVA + Tukey's HSD**) and whether page and category relate to click depth (**chi-squared**).
3. **Models** high- vs low-engagement clicks (**logistic regression**) and groups shoppers into personas (**K-Means**).
4. **Recommends** layout, pricing and targeting moves backed by those results.

Think of it as **reading footprints in a store**: every click is a footprint, statistics tells you which aisles truly attract more traffic, and clustering shows the different kinds of shoppers walking through.

---

## 3. Methodology: Stats & Modeling Toolkit

| Technique | Where it's used | Why it matters |
|---|---|---|
| **Data prep + feature engineering** | `notebooks/data_preparation_eda_visuals.ipynb` | Decodes categorical codes (country, category, colour, photo location) into analysis-ready features. |
| **EDA by week, location, price** | same | Where and when engagement happens (`bylocation_clicks_pricing.png`). |
| **One-way ANOVA** | `notebooks/statisticaltesting_ab_anova_chisquare_hypothesis.ipynb` | Do groups differ in what customers spend? |
| **Tukey's HSD** | same | *Which* groups differ, with family-wise error control (`tukeyshsd_results.png`). |
| **Chi-squared test of independence** | same | Is page number related to click depth? Is category? (`chisquared_results_ordercat_page.png`) |
| **Log transform + binary target** | `notebooks/logisticregmodeling_kmeansclustering.ipynb` | Un-skews click order; defines high- vs low-engagement clicks. |
| **Logistic regression (sklearn pipeline)** | same | Which features predict a high-engagement click. |
| **K-Means clustering (several k)** | same | Shopper personas, e.g. price-sensitive browsers vs decisive buyers (`diff_k-means_plots.png`). |

## 4. Key Findings

- **Page position matters.** Page number and click depth are strongly related (χ² ≈ 8,407, df = 8, p < 0.001): what's on early pages gets the attention.
- **Groups differ in spend, and Tukey's HSD pinpoints which pairs**, so changes can be targeted instead of applied everywhere.
- **Personas from clustering** turn raw clicks into segments marketing can act on.

---

## 5. Workflow

```text
data/e-shop clothing 2008.csv  (+ data description)
        │
        ▼  data_preparation_eda_visuals        ▶ decode, engineer features, EDA visuals
        ▼  statisticaltesting_ab_anova_chisquare ▶ ANOVA ▶ Tukey HSD ▶ chi-squared tests
        ▼  logisticregmodeling_kmeansclustering ▶ logistic regression ▶ K-Means personas
        │
        ▼
recommendations: layout (photo placement, page order) · pricing bands · targeting by persona
```

---

## 6. Repository Structure

```text
omnichannel_conversion_clickstream_intelligence/
├── data/
│   ├── e-shop clothing 2008.csv                       # raw clickstream (UCI)
│   └── e-shop clothing 2008 data description.txt      # code book for every variable
├── notebooks/                                         # read in this order
│   ├── data_preparation_eda_visuals.ipynb             # 1. prep + EDA
│   ├── statisticaltesting_ab_anova_chisquare_hypothesis.ipynb   # 2. hypothesis tests
│   └── logisticregmodeling_kmeansclustering.ipynb     # 3. ML models
├── bylocation_clicks_pricing.png                      # engagement by page location and price
├── chisquared_results_ordercat_page.png               # chi-squared results
├── tukeyshsd_results.png                              # pairwise comparisons
├── diff_k-means_plots.png                             # clusters at different k
└── LICENSE
```

**Study tip:** keeping the data's code book (`data description.txt`) next to the CSV is a small habit that saves every future reader an hour.

---

## 7. Quick Start

```bash
git clone https://github.com/alijrizvi/omnichannel_conversion_clickstream_intelligence.git
cd omnichannel_conversion_clickstream_intelligence
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn jupyter
jupyter notebook notebooks/
```

## 8. Limitations

- One store, one year (2008): patterns may not transfer to modern mobile shopping.
- "Engagement" is proxied by click order in the session, not by purchases.
- With 165k rows, almost any difference is statistically significant, so effect sizes matter more than p-values.

## 9. Credits

Data: [UCI Machine Learning Repository, Clickstream Data for Online Shopping](https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping).

---

*Built by [Ali Jazib Rizvi](https://alijrizvi.github.io) · [LinkedIn](https://www.linkedin.com/in/ali-jazib-rizvi) · [Medium](https://medium.com/@alijrizvi). Questions and critiques welcome.*
