# Global Perspectives: How YouTube Trends Differ Across the World

**Data Science Course Project | Spring 2025**

An exploratory data analysis project investigating how YouTube trending videos differ across ten countries, focusing on content characteristics, audience engagement, regional patterns, and factors associated with video popularity.

## Project Overview

YouTube is a global platform, yet the videos appearing in trending lists can vary considerably across countries. This project explores these differences using data from ten countries to identify patterns in video engagement, content categories, popular channels, publishing time, and audience interaction.

The main objective is to understand how trending-video characteristics vary across different markets and to communicate the findings through exploratory data analysis (EDA), statistical analysis, and data visualization.

### Countries Analyzed

- United States (US)
- Great Britain (GB)
- Germany (DE)
- India (IN)
- France (FR)
- Canada (CA)
- Japan (JP)
- South Korea (KR)
- Russia (RU)
- Mexico (MX)

## Research Questions and Analysis

The project explores several aspects of YouTube trending behavior:

### 1. Engagement and Controversy

- How are views, likes, dislikes, and comments distributed?
- Do controversial videos receive different levels of engagement compared to universally liked videos?
- Which countries have the highest proportion of videos with more dislikes than likes?

### 2. Tags and Clickbait

- Which video tags are most commonly associated with high engagement?
- Does using frequently appearing tags necessarily correspond to higher engagement?
- Do clickbait-style titles show different engagement patterns across countries?

### 3. Categories and Channels

- Which video categories receive the highest number of views globally?
- How do category preferences differ across countries?
- Which YouTube channels accumulate the most views in each country and globally?
- How do engagement metrics vary across video categories?

### 4. Publishing Time and Seasonality

- How do trending-video records vary by day of the week?
- Which publication hours are associated with higher aggregate views?
- Are there seasonal differences in average video views?

### 5. Video Metadata and Audience Interaction

- How does title length relate to average views?
- How do video description lengths vary across countries?
- How much time passes between publication and a recorded trending date?
- How do likes-to-views and comments-to-views ratios differ across countries?
- Which countries have the highest percentages of videos with ratings or comments disabled?

## Statistical Analysis

Two statistical tests are included in the notebook:

| Statistical Test | Purpose |
|---|---|
| One-Way ANOVA | Comparing video views across publication weekdays |
| Kruskal-Wallis H Test | Comparing likes-to-views ratios across video categories |

These tests complement the exploratory analysis by examining whether differences in the selected engagement measures are statistically detectable.

## Tools and Technologies

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Data Formats:** CSV, JSON
- **Environment:** Jupyter Notebook

## Dataset

The analysis uses country-specific YouTube trending-video datasets, together with JSON metadata files containing video category information.

Each country dataset includes variables such as:

- Video ID and title
- Channel name
- Category ID
- Publication and trending dates
- Tags
- Views, likes, dislikes, and comment counts
- Ratings and comments availability indicators
- Video descriptions

**Note:** The original dataset files are not included in this repository because of their combined size. The notebook requires the ten country-specific CSV files and their corresponding category JSON files to reproduce the complete analysis.

Expected file names include:

```text
USvideos.csv
GBvideos.csv
DEvideos.csv
INvideos.csv
FRvideos.csv
CAvideos.csv
JPvideos.csv
KRvideos.csv
RUvideos.csv
MXvideos.csv

US_category_id.json
GB_category_id.json
DE_category_id.json
IN_category_id.json
FR_category_id.json
CA_category_id.json
JP_category_id.json
KR_category_id.json
RU_category_id.json
MX_category_id.json
```

## Repository Contents

| File | Description |
|---|---|
| `Document.pdf` | Original Data Science assignment instructions |
| `YouTube-Videos-Analysis.ipynb` | Jupyter Notebook containing the analysis, code, and visualizations |
| `YouTube-Videos-Analysis-Report.pdf` | Written report presenting the methodology, findings, visualizations, and conclusions |

## How to Run

### 1. Install Dependencies

Make sure Python and Jupyter Notebook are installed.

Install the required Python packages:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### 2. Prepare the Dataset

Download the original YouTube trending-video dataset and its category metadata files.

Place all ten CSV files and their corresponding JSON files in the notebook's working directory.

### 3. Run the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `YouTube-Videos-Analysis.ipynb` and execute the cells in order.

## Key Limitations

- The dataset contains trending-video records only, rather than all uploaded YouTube videos. Therefore, the analysis describes patterns within trending records and cannot directly estimate the probability of a video becoming trending.
- Some videos appear in multiple trending-date records, which may affect aggregate engagement calculations.
- Country-level comparisons based on total views can be influenced by differences in dataset sizes.
- The analysis is observational and does not establish causal relationships between video characteristics and engagement.
- The statistical results should be interpreted in the context of the assumptions and limitations of the implemented tests.

## Academic Information

- **Course:** Data Science
- **Project:** Second Assignment – YouTube Videos Analysis
- **Semester:** Spring 2025
- **Project Focus:** Exploratory Data Analysis, Statistical Analysis, and Data Visualization

---

This project was completed as part of the Data Science course and demonstrates practical experience in exploratory data analysis, statistical testing, cross-country data comparison, and communicating data-driven insights through visualization.
