# 📱 Social Media Engagement Analytics

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-6E3CF1?logo=python&logoColor=white" />
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-Analysis-C127BF?logo=pandas" />
  <img alt="Matplotlib and Seaborn" src="https://img.shields.io/badge/Matplotlib-Seaborn-E93468" />
  <img alt="Plotly" src="https://img.shields.io/badge/Plotly-Interactive-EF8132?logo=plotly&logoColor=white" />
  <img alt="Google Colab" src="https://img.shields.io/badge/Google-Colab-F8D948?logo=googlecolab" />
</p>

[Open in Google Colab](https://colab.research.google.com/drive/1k_EY6l_zAE87fT3HjZEmRudDztpRiF5P) · [View the notebook](./Social_Media_Engagement_Analytics.ipynb) · [Read the project summary](./Social_Media_Engagement_Summary.pdf)

## 📌 Project Overview

Which social media format gets the most engagement? I explored **5,000 post records** from 2022 and 2023 and found that the answer depends on how we measure performance. Videos led by average engagement rate, while images had the highest median.

I used Python to compare post formats, topics, countries and audience groups. I also looked at impressions by weekday and watch time by device to suggest what a content team could test next.

## 🎯 Project Objectives

- Compare engagement across formats, topics and countries.
- Explore how engagement varies by age, verification status and sentiment.
- Identify the weekdays with the highest average impressions.
- Compare watch time across mobile, tablet and desktop devices.
- Check how unusually high rates affect the results.

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| 🐍 Python | Data analysis and automation |
| 🐼 Pandas | Cleaning, grouping and summarising records |
| 🔢 NumPy | Checking calculated engagement rates |
| 📊 Matplotlib and Seaborn | Statistical charts and dashboard |
| 📈 Plotly | Interactive daily engagement trend |
| ☁️ Google Colab | Running the notebook and downloading results |

## 📂 Dataset Information

| Attribute | Details |
| :--- | :--- |
| Period | 1 January 2022 – 31 December 2023 |
| Original dataset | 5,000 rows × 19 columns |
| Distinct post IDs | 4,991 |
| Distinct user IDs | 4,862 |
| Coverage | 10 countries, 4 formats and 8 topics |

📥 [Raw dataset](./social_media_engagement_Raw_Dataset.csv) · [Cleaned dataset](./Social_Media_Cleaned.csv)

## 🧹 Data Preprocessing

- Checked for duplicate rows. Some post IDs appeared more than once, but no two complete rows were identical.
- Converted posting dates to datetime and extracted weekdays.
- Standardised gender and sentiment labels and marked missing labels as unknown.
- Kept median estimates for age, likes, comments and shares separate from the original values.
- Created age groups, hashtag counts and engagement scores.

### 🧮 Engagement Calculation

**Engagement score** = Likes + Comments + Shares

**Engagement rate (%)** = Engagement score ÷ Impressions × 100

I checked the supplied rate against all **4,565 records** with complete action counts. Every calculation matched within rounding tolerance. I used the supplied rate for all 5,000 records.

## 📊 Key Findings & Insights

| Metric | Result |
| :--- | ---: |
| Post records | **5,000** |
| Total impressions | **250,068,664** |
| Median engagement rate | **25.39%** |
| Average watch time per record | **4,015 seconds** |

### 💡 What stood out?

- **Post format.** Video had the highest average rate (112.24%), while images led by median (26.44%). Across topics, food led by average (135.86%) and education by median (27.83%).
- **Country.** Brazil recorded the highest average rate (154.07%), followed by Australia (132.43%) and France (114.64%). The UAE had the highest median (27.31%).
- **Audience.** Verified accounts had a lower median rate than unverified accounts (23.67% versus 25.61%). Median engagement varied across age groups without a steady decline.
- **Posting patterns.** Tuesday averaged 51,309 impressions per record, compared with 48,119 on Thursday. Mobile had the longest average watch time at 4,088 seconds per record.
- **Sentiment.** Negative posts led by average rate. Median rates for negative, positive and neutral posts were much closer at 25.58%, 25.54% and 25.19%.

**Why compare mean and median?** The rate counts actions per impression. In 603 records, actions exceeded impressions. Small impression counts can push individual rates above 100% and raise the overall mean. The median helps describe a typical post.

## 📉 Data Visualizations

The notebook includes **11 individual charts**, including a correlation heatmap, a box plot of engagement by format, a violin plot of followers by sentiment and an interactive Plotly trend.

### 📱 Engagement Dashboard

[![Social media dashboard showing four KPIs and eight charts covering engagement, audience and device use](./Social_Media_Dashboard.png)](./Social_Media_Dashboard.png)

[View the full dashboard](./Social_Media_Dashboard.png) · [Open the dashboard section in Colab](https://colab.research.google.com/drive/1k_EY6l_zAE87fT3HjZEmRudDztpRiF5P#scrollTo=SocialDashboard)

## 🚀 Getting Started

1. Open the [Google Colab notebook](https://colab.research.google.com/drive/1k_EY6l_zAE87fT3HjZEmRudDztpRiF5P) and save a copy in Drive.
2. In **Load Dataset**, use the current raw CSV filename. Replace the existing URL line with the following.

   ```python
   DATA_URL = "https://raw.githubusercontent.com/Sharnitharaj/Social-Media-Engagement-Analytics/main/social_media_engagement_Raw_Dataset.csv"
   ```

3. Select **Runtime → Run all** to generate the analysis and dashboard.
4. Use the last two cells to download the cleaned CSV and dashboard PNG.

### 📦 Local Setup

For Jupyter Notebook, install the dependencies and open the downloaded notebook. Use the same CSV URL and skip the final Colab download cells.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn plotly
```

## 🧪 Data Validation

Run these checks after the feature engineering step.

```python
print(df_raw.shape)                   # (5000, 19)
print(df['post_id'].nunique())        # 4991
print(df['impression_count'].sum())   # 250068664
print(round(df['rate_pct'].median(), 2))  # 25.39
```

## 📁 Project Outputs

| File | Description |
| :--- | :--- |
| [Python notebook](./Social_Media_Engagement_Analytics.ipynb) | Code, outputs and interpretations |
| [Cleaned CSV](./Social_Media_Cleaned.csv) | Prepared records and derived fields |
| [Dashboard](./Social_Media_Dashboard.png) | Four KPI cards and eight charts |
| [Project summary](./Social_Media_Engagement_Summary.pdf) | Main findings and recommendations |

## ⚠️ Limitations & Next Steps

The dataset includes posting dates without clock times or time zones. It supports weekday comparisons, but cannot identify the best hour to post. The differences between groups are descriptive and do not establish cause and effect.

I would test images and videos on similar topics across Tuesdays and Thursdays, keeping posting times and audience sizes comparable. I would track impressions and median engagement separately to see whether greater reach also brings more interaction.

## 👩‍💻 Author

<p align="center">
  <b>Sharnitha Raj</b><br/>
  Data Analytics | Python<br/><br/>
  <a href="https://github.com/Sharnitharaj"><img alt="GitHub profile" src="https://img.shields.io/badge/GitHub-Sharnitharaj-black?logo=github" /></a>
</p>

---

<p align="center">⭐ Thank you for exploring this project!</p>
