# 🏥 Hospital Operations Analytics Dashboard – PostgreSQL | Power BI | Excel

## 🔍 Project Overview
This project is focused on hospital operations analytics. It analyzes 55,500 patient records from a multi-specialty hospital to uncover inefficiencies in admissions, length of stay, and billing performance — supporting data-driven decision making across clinical and financial operations.

## 📁 Dataset
The dataset includes patient demographics, medical conditions, admission and discharge dates, admission type (Emergency, Elective, Urgent), billing amount, insurance provider, length of stay, doctor, hospital, room details, medication, and test results.

## 🔑 KPIs Tracked
- Total Admissions
- Average Length of Stay (LOS)
- Average Billing Amount
- Total Revenue
- Emergency Admission Rate %

## 📈 Key Insights
- Average LOS of 16 days exceeds industry benchmarks indicating discharge planning inefficiency
- All 6 medical conditions show equal admission load of approximately 8,300 each
- Billing varies significantly for the same condition across insurance providers
- Medicare generates the highest total revenue across all conditions
- Emergency cases account for 33% of all admissions

## 💡 Recommendations
- Introduce structured discharge planning per condition to reduce LOS to 8 to 10 days
- Implement condition-based pricing bands to reduce billing inconsistencies
- Reallocate staffing and bed capacity to better support the 33% emergency admission load

## 🛠 Tools & Technologies
- PostgreSQL — data cleaning, deduplication, feature engineering
- Power BI — 3-page interactive dashboard with DAX measures
- Excel — KPI threshold configuration

## 🗂 Data Cleaning Steps
- Removed 5,500 duplicate records (10% of raw data)
- Standardized patient name casing using INITCAP()
- Engineered Length of Stay from admission and discharge dates
- Validated nulls, date integrity, and billing amounts

## 📊 Dashboard Pages
- Page 1: Executive Operations Overview
- Page 2: Admission and Efficiency Analysis
- Page 3: Billing and Financial Health

## 📌 Conclusion
This dashboard gives hospital operations managers clear visibility into admission patterns, length of stay inefficiencies, and billing performance to support better staffing decisions, pricing standardization, and improved bed utilization.
