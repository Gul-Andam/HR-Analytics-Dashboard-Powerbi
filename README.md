# HR Analytics Dashboard (Power BI)

An interactive HR analytics dashboard built to help leadership track workforce performance, attrition risk, and compensation equity across departments and locations — for a 54-employee organization.

**Core question driving the analysis:** Where is attrition concentrated, is pay equitable across gender and department, and how does workforce flexibility differ by location?

---

## 🔑 Key Metrics

| Metric | Value |
|---|---|
| Active Headcount | 54 |
| Average Tenure | 4.74 years |
| Overall Attrition Rate | 10.0% |

---

## 📊 Dashboard Sections

### 1. Location Summary & Top Earners
![Location Summary] <div "C:\Users\prime pc\Pictures\dashboard 6.JPG">

Breaks down headcount, average tenure, median salary, and remote eligibility by location (Islamabad, Karachi, Remote, Lahore, Faisalabad), alongside the top 10 highest-paid employees across departments.

### 2. Hires & Exits Over Time / Attrition Hotspots
![Attrition Hotspots](C:\Users\prime pc\Pictures\dashboard 5.JPG)

Tracks hiring and exit trends from 2018–2025, paired with a department-level attrition breakdown.

**Key finding:** Engineering shows a clear attrition hotspot at 23.1% (3 resignations), compared to ≤12.5% in every other department — flagging it as the primary retention risk area. Departments with zero resignations (HR, Finance) also show the highest average tenure, suggesting a link between low attrition and long-term engagement.

### 3. Salary Distribution & Pay Equity
![Salary Distribution](C:\Users\prime pc\Pictures\dashboard 4.JPG)

Compares average salary exposure by department and checks pay equity by gender.

**Key finding:** Engineering carries the highest average/total salary exposure (~130K), followed by Finance and Marketing. Sales and Customer Support show the lowest salary totals (~78–90K), pointing to function-based pay differences that could affect recruitment and retention competitiveness.

### 4. Headcount by Department & Employment Status
![Headcount by Department](C:\Users\prime pc\Pictures\dashboard 3.JPG)

**Key finding:** Engineering has both the largest active headcount and the largest number of resignations (3), making it the primary contributor to recent exits. Most other departments show only 0–1 resignations, meaning attrition is concentrated rather than spread evenly across the organization.

### 5. Workforce Distribution & Remote Eligibility
Islamabad (~26%) and Karachi (~24%) are the largest location groups, with Remote employees making up ~20% of total headcount. Remote employees are 100% remote-eligible, while Islamabad and Faisalabad show 0% remote eligibility — highlighting a location-driven policy split in workforce flexibility.

### 6. Performance vs Satisfaction
![Performance vs Satisfaction](C:\Users\prime pc\Pictures\dashboard 2.JPG)

**Key finding:** Employees with the lowest satisfaction rating (2) actually show the highest average performance score (~4.37) — an inverse relationship. Meanwhile, the highest satisfaction group (5) doesn't correspond to the highest performance (~3.82), suggesting satisfaction and performance aren't positively correlated in this dataset.

---

## 🛠️ Tools Used
- **Power BI** — dashboard design, data modeling, visualization
- **DAX** — custom measures (attrition rate, average tenure, salary aggregates, headcount by status)
- **Excel** — data cleaning and preparation

---

## 💡 Business Impact

This dashboard replaces manual HR reporting with a self-service tool — letting HR managers filter and drill into department, location, and tenure data instantly instead of waiting on ad-hoc reports, cutting reporting turnaround from days to minutes.

---

## 📁 Repository Structure
```
├── README.md
└── screenshots/
    ├── 01-location-summary.png
    ├── 02-attrition-hotspots.png
    ├── 03-salary-distribution.png
    ├── 04-headcount-department.png
    └── 05-performance-satisfaction.png
```

---

## 👤 Author
**Gul Andam** — Data Analyst & ML Engineer
- Portfolio: [gul-andam.github.io](https://gul-andam.github.io)
- LinkedIn: [gull-andam-48a2a1331](https://linkedin.com/in/gull-andam-48a2a1331)
- Kaggle: [gulandam](https://kaggle.com/gulandam)
