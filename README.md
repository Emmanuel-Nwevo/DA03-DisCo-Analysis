DA-03: Nigeria Power Supply & DisCo Performance Dashboard — 2025
3MTT NextGen Cohort | Data Analysis & Visualization Track | Capstone Project
---
Project Overview
This project analyses power supply and outage patterns across Nigeria's 11 electricity Distribution Companies (DisCos) using verified data from the Nigeria Electricity Regulatory Commission (NERC) 2025 quarterly reports.
The analysis covers energy off-take performance, energy accounting efficiency (EAE), aggregate technical commercial and collection (ATC&C) losses, and customer complaint patterns including interruption and loadshedding complaints — providing a data-driven picture of DisCo performance across Nigeria in 2025.
---
Project Brief
Detail	Information
Brief Code	DA-03
Track	Data Analysis & Visualization
Level	Beginner
Focus	Analyse power-supply/outage patterns per DisCo
Cohort	3MTT NextGen — Project & Portfolio Phase
Author	Emmanuel Orji Nwevo
Location	Abakaliki, Ebonyi State, Nigeria
---
Deliverables
Deliverable	File
Interactive Dashboard	`DA-03.pbix` — Power BI Desktop file
Cleaned Dataset 1	`01_NERC_Monthly_Energy_Performance_2025_FINAL.csv`
Cleaned Dataset 2	`02_NERC_ATCC_Losses_2025_CORRECTED.csv`
Cleaned Dataset 3	`03_NERC_DisCo_Complaints_Outages_2025_FINAL.csv`
Demo Video	Submitted via 3MTT portal
README	This document
---
Data Sources
All data is sourced directly from official NERC quarterly reports:
Dataset	Source	URL
Monthly Energy Performance	NERC 2025 Quarterly Reports — Appendix II	https://nerc.gov.ng/resources/nerc-reports/
ATC&C Losses	NERC Q1–Q4 2025 Quarterly Reports	https://nerc.gov.ng/resources/nerc-reports/
Complaints & Outages	NERC Q1, Q3, Q4 2025 — Appendix XII & Table 20	https://nerc.gov.ng/resources/nerc-reports/
Data Limitation: Complaint category breakdown is available for Q1, Q3 and Q4 only. Q2 complaint categories are not publicly disaggregated in the NERC Q2 report. Eko and Ikeja DisCos are absent from Q3 and Q4 complaint records due to state regulatory transfer — their Q1 data is included. Missing values were not treated as zero.
---
Key Metrics
Metric	Value
Total Energy Off-taken	31,308 GWh
Total Energy Billed	25,853 GWh
Energy Accounting Gap	5,455 GWh
Average EAE	81.65%
Average ATC&C Loss	43.15%
Total Reported Complaints	466,551
DisCos Analysed	11
Reporting Period	Q1–Q4 2025
---
Key Findings
1. Energy Performance
31,308 GWh of energy was off-taken compared with 25,853 GWh billed — creating a 5,455 GWh off-take-to-billing gap highlighting significant energy accounting losses across the sector.
2. EAE Performance
Ibadan DisCo recorded the highest average EAE at 88.50%, closely followed by Benin at 88.49% and Eko at 88.46% — indicating South-West DisCos lead in energy accounting efficiency. Enugu recorded the lowest EAE at 72.22%.
3. ATC&C Losses
The national average ATC&C loss was 43.15%. Kaduna recorded the highest average loss at 62.42% while Eko recorded the lowest at 25.15% — demonstrating a 37.27 percentage point performance gap within the same national system.
4. Complaint & Interruption Patterns
Port Harcourt recorded the highest total complaints at 96,308. Kaduna recorded the highest interruption-related complaints at 9,291 — the highest concentration of reported interruption complaints among all DisCos.
5. Loadshedding Patterns
Benin DisCo accounted for approximately 77% of reported loadshedding complaints across Q1, Q3 and Q4. Monthly EAE peaked at 83.78% in September and was lowest at 79.32% in March.
---
Recommendations
Prioritise high-loss DisCos — Kaduna, Jos and Kano require urgent technical and commercial loss-reduction interventions given persistently high ATC&C losses above 50%.
Investigate interruption complaint concentration — The concentration of interruption complaints in Kaduna and loadshedding complaints in Benin warrants investigation into operational factors driving these customer-reported service problems.
Improve complaint data completeness — Future analysis should incorporate complete quarterly complaint records and explicitly track reporting coverage so DisCo comparisons represent equivalent periods.
Address the energy accounting gap — The 5,455 GWh difference between energy off-taken and energy billed highlights the urgent need to improve metering coverage, billing accuracy and loss management processes across all DisCos.
---
Tools & Technologies
Tool	Purpose
Power BI Desktop	Interactive dashboard — 3 pages
Microsoft Excel	Data cleaning and verification
Python (Pandas)	Dataset inspection and validation
NERC Quarterly Reports	Primary data source
---
Dashboard Structure
The Power BI workbook contains 3 pages:
Page 1 — DA-03 Dashboard
Interactive dashboard with 5 KPI cards, DisCo/Quarter/Month slicers, interruption & loadshedding chart, ATC&C loss chart, EAE monthly trend, energy offtake vs billed chart, total complaints chart, and summary table.
Page 2 — Insights
Five key findings derived from the data with data limitation notes and source citations.
Page 3 — Recommendations
Four actionable recommendations for NERC, DisCos, and policymakers based on the analysis findings.
---
The Power BI dashboard file (.pbix) is included in this 
repository. To view the interactive dashboard:

1. Download DA-03.pbix from this repository
2. Open with Power BI Desktop (free download from 
   microsoft.com/power-bi)
3. All data is embedded — no external connections needed

Power BI Online Link (requires Microsoft account):
https://app.powerbi.com/groups/me/reports/9244b553-37d3-4c46-922a-d5370bc24e79/f1d35ffbbed0bdedd577?ctid=3db26e25-ecd9-44fb-844a-37b994f62d12&experience=power-bi&bookmarkGuid=d0c6fb84-5093-437c-83e7-18e7393ce2f1
How to Open
Download `DA-03.pbix`
Open with Power BI Desktop (free — download from microsoft.com/power-bi)
All data is embedded — no external connections required
Use the DisCo, Quarter and Month slicers to explore patterns interactively
---
Author
Emmanuel Orji Nwevo
Data Analytics Trainee — 3MTT NextGen Cohort
Abakaliki, Ebonyi State, Nigeria
Email: jachinmanwevo@gmail.com
GitHub: github.com/Jachinma-Nwevo
> *Submitted for the 3MTT NextGen Capstone Project & Portfolio Phase*
> *Data Analysis & Visualization Track — DA-03*
> *Submission Deadline: 21st August 2026*
---
Data Source: Nigeria Electricity Regulatory Commission (NERC) 2025 Quarterly Reports. Analysis covers Q1–Q4 2025 for 11 DisCos across Nigeria.
