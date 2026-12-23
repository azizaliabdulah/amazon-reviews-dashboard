# Amazon Reviews Dashboard

An interactive dashboard that helps answer one question: **which products and brands do customers rate well, and where do the complaints sit?**

Built with Python, Pandas, Plotly and Streamlit on 4,854 product reviews from Amazon India.

## Questions it answers

| Question | Where to look |
|---|---|
| How do positive and negative reviews compare? | Sentiment distribution |
| Which brands have the most products and the best ratings? | Top brands, Top rated brands |
| Which products collect the most negative reviews? | Top products with negative reviews |
| Does a higher price mean a better rating? | Price vs rating |
| How deep are the discounts? | Discount distribution |

You can filter every view by brand, sentiment and rating.

## What the data shows

- **91.6%** of reviews are labelled positive (4,448) and **8.4%** negative (406).
- The average rating is **4.54 out of 5**.
- The median discount is about **56%**.
- **boAt** appears most often, with 205 records.

## Data quality

- **196 rows** had a discounted price above the original price. I left them out of the discount figures instead of forcing them to zero.
- The dataset has **no 3-star reviews**, so the average rating and the positive share may look better than they really are.
- Every 4 and 5-star review is labelled positive and every 1 and 2-star review negative, so sentiment repeats the rating and adds no separate signal.

## Data source

[Cleaned Amazon Sales & Reviews Dataset](https://www.kaggle.com/datasets/nadaarfaoui/cleaned-amazon-sales-and-reviews-dataset) by Nada Arfaoui on Kaggle, licensed under Apache 2.0. The data was already cleaned when published. My work covers the discount checks, the analysis and the dashboard.

## Run it

```bash
git clone https://github.com/azizaliabdulah/amazon-reviews-dashboard.git
cd amazon-reviews-dashboard
pip install -r requirements.txt
streamlit run app.py
```

## Files

| File | Purpose |
|---|---|
| `app.py` | The interactive dashboard |
| `analysis.py` | Prints a summary and saves the charts as images |
| `cleaned_dataset.csv` | The dataset from Kaggle |

---

**Abdulaziz Al-Ahmari** · Business Analyst · [GitHub profile](https://github.com/azizaliabdulah)
