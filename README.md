# 🏆 FIFA World Cup 2026 — Tactical & Player Valuation Dashboard

An interactive two-page **Power BI** dashboard analyzing team tactical performance, possession impact, Expected Goals (xG) efficiency, individual player contributions, age demographics, and squad market valuations across the FIFA World Cup 2026 dataset.

---

## 📊 Dashboard Preview

### 1. Team & Possession Analysis
![Team Analysis Dashboard](screenshots/Team_Analysis.png)

### 2. Player Stats & Market Value
![Player Stats Dashboard](screenshots/Player_Stats.png)

---

## 🎯 Key Insights

### Team & Tactical Performance
* **Possession Drives Wins:** Teams in the **High Possession** group achieved a **64.9% win rate**, compared to **33.3%** for Equal Possession and just **14.3%** for Low Possession.
* **Clinical Finishing (Goals vs. xG):** **England** (20 goals vs. 13.5 xG) and **France** (20 goals vs. 15.6 xG) led the tournament in scoring, significantly outperforming their Expected Goals, while **Spain** slightly underperformed its xG (14 goals vs. 16.0 xG) despite maintaining an **87.5% win rate**.
* **Top Performers:** **Argentina** and **Spain** topped the win-rate leaderboard at **87.5%** across 8 matches, with **Norway** recording the highest shot accuracy (**45.8%**).

### Player Contributions & Market Valuation
* **Squad Valuation:** Across **1,248 players**, the total tournament market value reached **€19.3bn**, led by Forwards (**€6.2bn**), Midfielders (**€6.1bn**), Defenders (**€5.8bn**), and Goalkeepers (**€1.3bn**).
* **Top Contributors:** **Kylian Mbappé** led all players with **14 goal contributions** (10 goals, 4 assists), followed by **Lionel Messi** with **12** (8 goals, 4 assists), while **Michael Olise** topped the assist chart with **8 assists**.
* **Age Profile:** The tournament average age is **27.4 years**, following a near-normal distribution peaking at **27 years old (124 players)**.
* **Highest Market Value:** **Erling Haaland** and **Lamine Yamal** lead player valuations at **€200.00M** each, followed by **Kylian Mbappé** (**€180.00M**).

---

## 🛠️ Tools & Techniques Used
* **Power BI Desktop:** Interactive multi-page reporting, custom navy/gold theme (`#152238`), KPI cards, scatter plots, stacked bar charts, and dynamic slicers.
* **DAX (Data Analysis Expressions):** Custom measures for Win Rate %, Shot Accuracy %, Total Market Value, Goal Contributions, and Average Age.
* **Data Cleaning & Preparation (Python / Pandas):** Cleaned and structured match, squad, and player datasets (`football_clean_data`, `players_clean_data`).
* **UX & Navigation:** Seamless **Page Navigation** action buttons and cross-filtering by `Team Name`, `Possession Group`, and `Position`.

---

## 🚀 How to Use
1. Download the interactive Power BI file directly from **[Google Drive (FIFA World Cup 2026 Dashboard.pbix)](https://drive.google.com/file/d/1dBZRfDkJgEur1Rm8Hgc_v33-nusxWj98/view?usp=sharing)**.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Use the sidebar navigation buttons (`Ctrl + Click` in Desktop) to switch between **Team Analysis** and **Player Stats**, and apply the slicers to explore specific teams, positions, or possession groups.

---

## 📂 Data Source
* **Original Raw Dataset:** [FIFA World Cup 2026 Dataset (GitHub - mominullptr)](https://github.com/mominullptr/FIFA-World-Cup-2026-Dataset)
* **Processed Datasets:** Cleaned, merged, and consolidated from multiple raw tables into `football_clean_data.csv` and `players_clean_data.csv` using Python (Pandas).


---

## 📫 Connect with Me
* **LinkedIn:** [Ebrahim Mowafy](https://linkedin.com/in/ebrahim-mowafy-66468029b)
* **GitHub:** [ebrahimelmowafy25-py](https://github.com/ebrahimelmowafy25-py)


