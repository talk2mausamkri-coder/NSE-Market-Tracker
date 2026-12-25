# NSE-Market-Tracker
📈 Live NSE Market Tracker (Power BI + Real-Time Google Sheets Pipeline)


📌 Project Overview

An automated Real-Time Stock Market Analytics Dashboard built in Microsoft Power BI, connected directly to a live Google Sheets GOOGLEFINANCE() feed via Power BI's Web Connector.

🖼️ Dashboard Previews & Date-Range Deep-Dives


1. Full-Year Live NSE Market Tracker (Latest Price: ₹2.47K | 52W High: ₹3.35K | 52W Low: ₹1.98K)


2. Market Trend & Volume View 2


3. Date-Filtered Market Analysis View 3


4. Date-Filtered Market Analysis View 4


5. Date-Filtered Market Analysis View 5


🎯 Key Market Metrics (DAX Measures)

• Latest Closing Price: Latest Price = LASTNONBLANKVALUE(TCS_Data[Date], AVERAGE(TCS_Data[Close])) → ₹2.47K
• 52-Week High: 52W High = MAX(TCS_Data[High]) → ₹3.35K
• 52-Week Low: 52W Low = MIN(TCS_Data[Low]) → ₹1.98K
• Average Daily Volume: Avg Volume = AVERAGE(TCS_Data[Volume]) → 4.38M

🛠️ Live Data Pipeline Architecture

1. Live Data Source (Google Sheets): Pulled 1-year daily NSE trading metrics (Date, Open, High, Low, Close, Volume) using =GOOGLEFINANCE("NSE:TCS", "all", TODAY()-365, TODAY()) and published as a live .csv endpoint.
2. Power BI Web Connector & ETL: Ingested live web data into Power BI Desktop, standardized timestamp columns to Date format in Power Query, and enabled one-click live refresh.
3. Interactive Visuals: Combined Executive KPI cards, daily closing price area trends, trading volume bar charts, and a continuous Date Range Slider.

📂 Repository Contents

• LIVE NSE MARKET TRACKER (TCS) — REAL TIME GOOGLE SHEETS PIPELINE.pbix — Interactive Power BI Desktop report with live web connection
• README.md — Project documentation and embedded dashboard previews
