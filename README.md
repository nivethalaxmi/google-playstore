# 📱 Google Play Store Apps Analysis – Power BI Mini Project

An interactive Power BI dashboard built from **Google Play Store app data** (cleaned dataset with ~9,600 apps).
It helps answer one question: *which category, price and type of app performs best?*

## 🔍 Dashboard Pages
| Page | What it shows |
|------|---------------|
| Category & App Performance | KPI cards (Total Apps, Avg Rating, Installs, Reviews), top 5 apps by installs, top 5 genres by rating |
| Pricing, Type & Trend | Free vs Paid split, top 5 apps by price, detail table |

## 💡 Key Insights
- Free apps lead in both app count and total installs.
- Family, Game and Tools are always in the Top 5 by installs.
- More reviews does not always mean a higher rating.

## 🛠️ Tools Used
- **Power Query:** data cleaning (data types, duplicates, Installs and Price columns)
- **Power BI:** data modeling and dashboard
- **PowerPoint:** project presentation

## 📁 Project Structure
```
google-play-store-analysis/
│
├── README.md
├── miniproject1.pbix                        # Power BI report
├── Google_Play_Store_Presentation.pptx      # Project presentation
├── data/
│   └── googleplaystore_cleaned.csv          # Cleaned dataset
└── screenshots/                             # Dashboard images (optional)
    ├── page1.png
    └── page2.png
```

## ▶️ How to Open
1. Download or clone this repository.
2. Open `miniproject1.pbix` in **Power BI Desktop**.
3. If data is missing: *Transform data → Data source settings* and point to `data/googleplaystore_cleaned.csv`.

## 🚀 Next Steps
- Analyze review text
- Connect to live data
- Add an iOS dataset for comparison

## 👩‍💻 Author
**Nivetha** – BCA Graduate | Aspiring AI / Data Developer
