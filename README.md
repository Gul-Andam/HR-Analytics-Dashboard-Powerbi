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
![Location Summary] <img width="839" height="541" alt="dashboard 6" src="https://github.com/user-attachments/assets/a625d9a1-b6f6-4e47-b220-ed58063f2d48" />


Breaks down headcount, average tenure, median salary, and remote eligibility by location (Islamabad, Karachi, Remote, Lahore, Faisalabad), alongside the top 10 highest-paid employees across departments.

### 2. Hires & Exits Over Time / Attrition Hotspots
![Attrition Hotspots] <img width="861" height="539" alt="dashboard 5" src="https://github.com/user-attachments/assets/d170d1ff-0c71-484e-b4ea-5f35b34d46d3" />


Tracks hiring and exit trends from 2018–2025, paired with a department-level attrition breakdown.

**Key finding:** Engineering shows a clear attrition hotspot at 23.1% (3 resignations), compared to ≤12.5% in every other department — flagging it as the primary retention risk area. Departments with zero resignations (HR, Finance) also show the highest average tenure, suggesting a link between low attrition and long-term engagement.

### 3. Salary Distribution & Pay Equity
![Salary Distribution] <img width="867" height="542" alt="dashboard 4" src="https://github.com/user-attachments/assets/4f97e794-c362-452f-9692-a1b069e379a9" />


Compares average salary exposure by department and checks pay equity by gender.

**Key finding:** Engineering carries the highest average/total salary exposure (~130K), followed by Finance and Marketing. Sales and Customer Support show the lowest salary totals (~78–90K), pointing to function-based pay differences that could affect recruitment and retention competitiveness.

### 4. Headcount by Department & Employment Status
![Headcount by Department] <img width="866" height="536" alt="dashboard 3" src="https://github.com/user-attachments/assets/ef3849dd-87e8-4baf-9d46-cf97ee8e5634" />


**Key finding:** Engineering has both the largest active headcount and the largest number of resignations (3), making it the primary contributor to recent exits. Most other departments show only 0–1 resignations, meaning attrition is concentrated rather than spread evenly across the organization.

### 5. Workforce Distribution & Remote Eligibility
Islamabad (~26%) and Karachi (~24%) are the largest location groups, with Remote employees making up ~20% of total headcount. Remote employees are 100% remote-eligible, while Islamabad and Faisalabad show 0% remote eligibility — highlighting a location-driven policy split in workforce flexibility.

### 6. Performance vs Satisfaction
![Performance vs Satisfaction] <img width="878" height="537" alt="dashboard 2" src="https://github.com/user-attachments/assets/903e6d14-737c-4a52-a813-2ef185e4482e" />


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
