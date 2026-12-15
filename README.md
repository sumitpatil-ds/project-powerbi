# Digital Marketing Campaign Analysis Dashboard

An interactive **Power BI** dashboard that analyses the performance of digital marketing campaigns across channels, campaign types, customer segments and companies. It helps answer: *Which campaigns and channels give the best ROI? How do clicks trend over time? Which segments engage and convert best?*

![Dashboard Preview](images/dashboard_preview.png)
<!-- Add a screenshot of your dashboard at images/dashboard_preview.png -->

---

## Objectives

- Track overall campaign performance with headline KPIs (ROI, Clicks, Impressions).
- Compare ROI across different campaign types.
- Understand how marketing spend is distributed across channels.
- Identify time trends in audience clicks.
- Analyse conversion rate and engagement score by channel and customer segment.
- Let users slice the data interactively by channel, date, segment, company and campaign type.

---

## Dataset

Single table: **`Marketing_Data`**

| Column | Description |
|---|---|
| `Campaign_ID` | Unique ID of each campaign |
| `Company` | Company running the campaign |
| `Campaign_Type` | Type of campaign (e.g. email, social, influencer, display, search) |
| `Channel_Used` | Marketing channel used |
| `Customer_Segment` | Target audience segment |
| `Date` | Campaign date |
| `Impressions` | Number of times the ad was shown |
| `Clicks` | Number of clicks received |
| `Conversion_Rate` | Share of clicks that converted |
| `Engagement_Score` | Audience engagement rating |
| `ROI` | Return on investment |

> Source: _add dataset source/link here (e.g. Kaggle)_  
> Records: _add row count here_

---

## Dashboard Components

**KPI Cards**
- Total ROI
- Total Clicks
- Total Impressions
- Campaign ID (campaign count/reference)

**Visuals**
| Visual | What it shows |
|---|---|
| Clustered bar chart | ROI by Campaign Type |
| Donut chart | Number of campaigns by Channel Used |
| Line chart | Clicks over Date (trend) |
| Clustered bar chart | Channel count by Conversion Rate |
| Clustered column chart | Customer Segment count by Engagement Score |

**Slicers (filters)**
- Channel Used
- Date
- Customer Segment
- Company
- Campaign Type

---

## Key Insights

_Fill these in from your own dashboard, for example:_

- Campaign type **___** delivers the highest ROI.
- Channel **___** accounts for the largest share of campaigns.
- Clicks peak during **___**.
- Segment **___** shows the highest engagement.

---

## Tools & Technologies

- **Power BI Desktop**: data modelling, visuals, slicers
- **Power Query**: data cleaning and transformation _(if used)_
- **DAX**: calculated measures _(if used)_

---

## Repository Structure

```
├── digital_campaign_anlysis_dashboard.pbix   # Power BI report file
├── data/                                      # Dataset (CSV/Excel)
├── images/
│   └── dashboard_preview.png                  # Dashboard screenshot
└── README.md
```

---

## How to Use

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
3. Open `digital_campaign_anlysis_dashboard.pbix`.
4. Use the slicers to filter by channel, date, segment, company and campaign type.
5. If Power BI asks for the data source, point it to the file in the `data/` folder (**Home → Transform data → Data source settings**).

---

## Author

**Sudarshan Patil**  
Aspiring Data Analyst | B.Tech CSE, DBATU  
📧 sudarshanp327@gmail.com  
🔗 LinkedIn: _add link_ | GitHub: _add link_

---

⭐ If you found this project useful, consider giving the repo a star!
