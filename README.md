# Marketing ROI Analysis — Advertising Spend vs Sales Performance
**Tool:** Tableau Public  
**Dataset:** Advertising Sales Dataset — [Kaggle](https://www.kaggle.com/datasets/yasserh/advertising-sales-dataset)

---

## Business Problem

Marketing budgets are rarely unlimited. Every pound spent on one channel is a pound not spent on another. This analysis answers the question:

**Which advertising channels — TV, Radio, or Newspaper — have the strongest relationship with sales, and where should marketing budget be prioritised?**

For small and medium businesses, this kind of analysis is the difference between spending on instinct and spending on evidence.

---

## Dataset

- **Source:** Kaggle — Advertising Sales Dataset
- **Size:** 200 observations × 4 columns
- **Columns:** TV Ad Budget ($), Radio Ad Budget ($), Newspaper Ad Budget ($), Sales ($)

Each row represents a market where a different combination of advertising spend was used. The dataset allows direct comparison of how each channel's spend level correlates with the sales generated.

---

## Tools Used

- **Tableau Public** — interactive dashboard with scatter plots and trend line analysis

---

## Dashboard

**[View the live interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/hifza.khalid/viz/HKAnalytics-MarketingROIAnalysis/MarketingROIAnalysisAdvertisingSpendvsSalesPerformance)**

![Marketing ROI Dashboard](dashboard.png)

---

## Methodology

1. **Data load** — connected the CSV directly to Tableau Public web authoring
2. **Spend by Channel bar chart** — compared total advertising spend allocated across TV, Radio and Newspaper to show budget distribution
3. **Scatter plots with trend lines** — plotted each channel's spend against sales individually, with linear trend lines to visualise the strength of each relationship
4. **Dashboard assembly** — combined all four views into a single dashboard for side-by-side comparison

---

## Key Findings

- **TV advertising has the strongest relationship with sales.** The TV vs Sales scatter plot shows a clear, steep upward trend — as TV spend increases, sales increase consistently. Of the three channels, TV delivers the most reliable return.

- **Radio shows a moderate positive relationship with sales.** The trend line is upward but less steep than TV, suggesting Radio has a meaningful but secondary impact on sales performance.

- **Newspaper advertising has the weakest relationship with sales.** The Newspaper vs Sales trend line is nearly flat, indicating that increasing newspaper spend has little predictable impact on revenue. This channel represents the lowest return on investment of the three.

- **TV receives the largest share of budget and justifies it.** The Spend by Channel bar chart shows TV dominates budget allocation — and the scatter plot confirms this is the right call given its performance.

---

## Business Recommendations

1. **Prioritise TV and Radio over Newspaper** — the data clearly shows Newspaper spend does not reliably translate to sales. Businesses should redirect Newspaper budget toward TV or Radio where the return is demonstrably stronger.

2. **For skincare and beauty brands** — this finding mirrors what digital marketing data consistently shows: broad-reach channels (TV equivalent: Instagram/TikTok) outperform print (Newspaper equivalent: magazine ads) for driving direct sales. The principle is the same even when the channels differ.

3. **Test Radio as a cost-efficient secondary channel** — Radio typically costs less than TV while still showing a positive sales relationship. For businesses with limited budgets, Radio may offer the best cost-per-impact ratio.

4. **Do not cut all Newspaper spend immediately** — while the overall relationship is weak, there may be specific markets or demographics where it performs. A more targeted approach (testing and measuring at segment level) is recommended before eliminating the channel entirely.

---

## How to Use

1. Download `advertising.csv` from the Kaggle link above
2. Open [Tableau Public](https://public.tableau.com) and connect to the CSV
3. Recreate the four sheets: Spend by Channel (bar chart), TV vs Sales, Radio vs Sales, Newspaper vs Sales (scatter plots with trend lines)
4. Go to Analysis → uncheck Aggregate Measures for the scatter plots
5. Assemble into a dashboard

---

## About HK Analytics

Data analytics consultancy helping small businesses understand their data.  
[Live Dashboard](https://public.tableau.com/app/profile/hifza.khalid/viz/HKAnalytics-MarketingROIAnalysis/MarketingROIAnalysisAdvertisingSpendvsSalesPerformance) | [Linktree](https://linktr.ee/hkanalyticsuk) | hello@hkanalytics.co.uk
