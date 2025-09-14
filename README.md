# 📊 Banking Risk & Loan Analysis Dashboard  

## 🔹 Problem Statement  
Banks face significant challenges in managing credit risk and ensuring lending portfolios are sustainable.  
The objective of this project is to leverage data to:  
- Identify **high-risk clients** and exposure.  
- Analyze **loan vs deposit behavior**.  
- Monitor **portfolio concentration** and **risk evolution over time**.  

---

## 🔹 Solution  
We developed an **interactive Power BI dashboard** that integrates multiple datasets, applies preprocessing through an **ETL pipeline**, and delivers key insights into:  
- Credit risk analysis  
- Loan growth trends  
- Deposit adoption and concentration  
- Client-level portfolio behavior  

---

## 🔹 Dataset Description  
The project combines multiple datasets, linked through relationships:  
- **Client-Banking** → Core table with client demographics, deposits, loans, income, and risk weighting  
- **Banking Relationship** → Retail, Corporate, Institutional classifications  
- **Gender** → Client gender details  
- **Investment Advisor** → Assigned advisor per client  
- **Period (Date Table)** → Calendar table for trend analysis  

---

## 🔹 ETL & Data Preprocessing  

### Data Cleaning  
- Removed duplicates  
- Standardized categorical values (Loyalty tiers, Relationship names)  
- Converted numeric fields (Deposits, Loans, Risk Weighting) into correct datatypes  

### Data Transformation  
- **Unpivoted columns**: Checking, Savings, FCY accounts → unified Account Type & Deposit Amount  
- Created **Income Band Buckets** (Low, Mid, High)  
- Derived **Risk Category** (Low, Medium, High) from Risk Weighting (1–5 scale)  
- Built a **Date Table** for YOY and MOM analysis  

### Data Modelling  
- **Relationships Established**:  
  - Client-Banking ↔ Relationship  
  - Client-Banking ↔ Gender  
  - Client-Banking ↔ Advisor  
  - Client-Banking ↔ Period  
- **Calculated Columns**:  
  - Engagement Timeframe  
  - Engagement Days  
  - Income Band  
  - Processing Fees  
  - Risk Category  
  - Credit Card Balance Band  
- **Calculated Tables**:  
  - Date Table (for time intelligence)  
  - Metric Selector (toggle between Loans, Clients, Deposits)  
  - Measure Selector (dynamic switching, e.g. Loans by Risk vs Clients by Risk)  
  - Top N Clients Table (for Top Borrower/Risky Client visuals)  
- **DAX Measures**:  
  - KPIs (Total Loans, Total Deposits, Avg Loan per Client, Loan-to-Deposit Ratio)  
  - Risk measures (High-Risk Clients, High-Risk Exposure %, Avg Risk Score)  
  - Trend measures (Loan Growth %, Deposit Growth %, Risk Migration %)  

---

# 📊 Dashboards  

## 📌 1. Overview Dashboard — Visuals & KPIs  

**KPIs & Gauges**  
- Total Deposits vs Target ($3.77bn vs $5bn)  
- Total Loans vs Target ($2.6bn vs $5bn)  
- Risk % (16.4%)  
- Total Loan Value ($2.6bn)  
- Avg Risk Score (2.25)  
- Loan Target & YoY Loan Growth %  
- Avg Loan per Client ($884.45K)  
- Checking vs Savings % (57.96%)  

**Charts & Visuals**  
- Deposits vs Loans by Banking Relationship (Bar Chart)  
- Deposits & Loans Over Time (Line Chart)  
- Avg Risk Score per Year (Line Chart)  
- Loans by Occupation (Bar Chart)  
- Client Profile Card (Clients count, Avg Age, Gender Split, Nationality, Map)  

---

## 📌 2. Loan Analysis Dashboard — Visuals & KPIs  

**KPIs**  
- Loan-to-Deposit Ratio (0.88)  
- Avg Loan Size ($603.46K)  
- % High-Risk Loan (24.20%)  
- % Clients with Loans (99.52%)  
- Top 10 Borrowers % of Total Loans (1.30%)  

**Charts & Visuals**  
- Top Loan Concentration by Occupation (Treemap)  
- Avg Loan Size by Loyalty Tier (Bar Chart)  
- Loans vs Age colored by Risk (Scatter Plot)  
- Loans by Risk Category (Bar Chart)  
- % of Clients by Risk Bucket (Donut Chart)  
- YOY Loan Growth for past 5 years (Waterfall Chart)  

---

## 📌 3. Deposit Analysis Dashboard — Visuals & KPIs  

**KPIs**  
- Avg Deposits per Client ($685.27K)  
- Top 10% Deposits Share (17.31%)  
- Deposit Penetration % (98.8%)  

**Charts & Visuals**  
- Deposits by Banking Relationship & Loyalty Tier (Donut + Bar Breakdown)  
- Deposit Growth Trend 2010–2023 by Income Tier (Area/Line Chart)  
- Deposits by Account Type per Relationship (Clustered Column Chart)  
- Loyalty Classification Summary (Matrix/Table)  
- Deposit Contribution by Fee Structures (Bar Chart)  

---

## 📌 4. Risk Analysis Dashboard — Visuals & KPIs  

**KPIs**  
- High-Risk Exposure ($614M)  
- High-Risk Clients (482)  
- Risk Exposure from Top 5 Clients ($19M)  

**Charts & Visuals**  
- Avg Risk Over Time (Line Chart)  
- Loans by Risk Category per Credit Card Balance Band (Stacked Column Chart)  
- Clients by Risk Category (Donut Chart)  
- Loyalty vs Risks (Stacked Area Chart)  
- Clients & Loans by Risk (Matrix/Table)  
- Income vs Loan Risks (Scatter Plot)  
- Risk Exposure by Nationality (Bar Chart)  

---

## 🔹 Conclusion  
This project delivers a **comprehensive banking risk and loan analysis dashboard** in Power BI. Using structured data, ETL preprocessing, calculated columns/tables, and advanced DAX measures, the dashboards provide:  
- **Risk visibility** at client, product, and portfolio levels  
- **Actionable insights** for credit risk and portfolio concentration  
- **Decision support** for minimizing loan losses and improving financial strategies  

---

## 🔹 Screenshots  

<img width="940" height="525" alt="image" src="https://github.com/user-attachments/assets/b3decbd8-e584-4147-a658-ad4ff3fa4001" />
<img width="940" height="521" alt="image" src="https://github.com/user-attachments/assets/32f12362-e184-4f1c-b286-e482adb22821" />
<img width="940" height="509" alt="image" src="https://github.com/user-attachments/assets/784fd4e6-6cff-45df-851a-14868f31f725" />
<img width="940" height="523" alt="image" src="https://github.com/user-attachments/assets/185dc55f-6fdb-4d47-8702-8f83bc9728ee" />

---

## 🔹 How to Run  
1. Load the provided dataset(s) into Power BI Desktop  
2. Ensure relationships are established as per schema  
3. Import the DAX measures and calculated tables  
4. Refresh the model and view dashboards  

---

## 🔹 Future Improvements  
- Add predictive ML models for credit default risk  
- Integrate live data from banking APIs  
- Automate ETL pipeline with Power Automate / Dataflows  

---
