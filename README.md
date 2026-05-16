# Orion Petroleum — Retirement & Pension Gap Analysis

> **Power BI · HR Analytics · Workforce Planning · DAX**

A workforce intelligence dashboard built for Orion Petroleum LTD. It answers one question leadership should always be able to answer: *who is leaving, when, and what does it cost us?*

---

## The Problem

Orion Petroleum is planning a refinery expansion — scaling capacity, boosting output, improving efficiency. But an internal workforce review uncovered a risk hiding in plain sight:

A wave of experienced engineers and operations staff are approaching retirement within the next five years. At the same time, the expansion requires **150 employees**. Current headcount: **120**. Post-retirements: **107**.

That's a **43-person gap** — a 28.7% shortfall — at exactly the wrong moment.

---

## Dashboard Preview

| View | Description |
|------|-------------|
| **Main Dashboard** | KPI summary, retirement wave chart, department cost breakdown, employee table |
| **Flip Card (Hidden)** | "TAP TO SEE COST" button with glowing hint — pension cost hidden by default |
| **Flip Card (Revealed)** | ₦3.75M pension obligation surfaces on demand |

<img width="772" height="432" alt="Screenshot 2026-05-14 103151" src="https://github.com/user-attachments/assets/dc10e9e6-b785-47b8-90df-934739f8e956" />


<img width="773" height="436" alt="Screenshot 2026-05-14 103457" src="https://github.com/user-attachments/assets/8f7bc7ff-08a8-41fc-b29f-8e8c70208c8d" />

---

## Key Findings

| Metric | Value |
|--------|-------|
| Total Employees | 120 (68M · 52F) |
| Future Workforce | 107 (post-retirements) |
| Required Workforce | 150 |
| Workforce Gap | **43 employees (28.7% shortfall)** |
| Retiring ≤ 5 Years | **13** |
| Retiring 3–5 Years | 9 |
| Total Pension Cost | **₦3,750,000** |

### Pension Cost by Department

| Department | Cost | Share |
|------------|------|-------|
| HR | ₦1.03M | 27.5% |
| Maintenance | ₦1.03M | 27.5% |
| Operations | ₦0.92M | 24.5% |
| Engineering | ₦0.77M | 20.5% |

---

## Dashboard Features

### Flip Card — Pension Cost Reveal
The ₦3.75M figure is hidden behind a **"TAP TO SEE COST"** button. Built using **Power BI Bookmarks** — two saved states toggled by button actions. The button carries a pulsing glow effect to signal interactivity.

Why hide it? Showing a large financial number before context anchors how everything else is read. The dashboard surfaces workforce risk first. The cost is the punctuation.

### Conditional Red Formatting — Employee Table
Employees retiring in ≤ 5 years are flagged red directly in the data table — by name, age, department, and years remaining. Three employees are in the immediate zone:

- **Yusuf Ogunleye** — HR — 5 years
- **Hauwa Olatunji** — Engineering — 5 years  
- **Aisha Nwosu** — Operations — 4 years

### Retirement Wave Chart (2025–2060)
A line chart projecting the number of employees retiring each year through 2060. The spike pattern in the **2033–2045 window** is the critical decade — new hires need to be onboarded and knowledge-transferred before that wave lands.

### Department Slicer
Top-right filter lets any manager drill the entire dashboard to a single department in one click.

---

## DAX Logic

```dax
-- Years to retirement per employee
Years_To_Retirement = 60 - [Age]

-- Flag employees retiring within 5 years
Retiring_Flag = IF([Years_To_Retirement] <= 5, "Critical", "Stable")

-- Future workforce count
Future_Workforce = COUNTROWS(FILTER(Employees, [Years_To_Retirement] > 0))

-- Workforce gap against target
Workforce_Gap = 150 - [Future_Workforce]
```

---

## Employment Type Split

| Type | Count | % |
|------|-------|---|
| Full-time | 62 | 51.67% |
| Contract | 58 | 48.33% |

Nearly half the workforce is on contract. Contract staff are not included in pension liability — but they add succession uncertainty that the pension numbers alone don't capture.

---

## Strategic Recommendations

| Priority | Action | Timeline |
|----------|--------|----------|
| 🔴 High | Start succession planning for 3 red-flagged employees now | Immediate |
| 🔴 High | Launch hiring programme for 43 net new positions | Q1 2026 |
| 🟡 Medium | Provision ₦3.75M pension liability across budget cycles | Next cycle |
| 🟡 Medium | Review contract-to-permanent conversions in critical roles | 6–12 months |
| 🟢 Long-term | Build graduate pipeline with petroleum engineering institutions | 12–24 months |

---

## Skills Used

**Technical**
- Power BI Dashboard Design
- DAX Measures & Calculated Columns
- Bookmark Interactions (Flip Card UX)
- Conditional Formatting
- Department Slicer / Filter Logic
- Time-Series Retirement Projection

**Business**
- HR Analytics & Workforce Planning
- Pension & Financial Modelling
- Succession Risk Identification
- Executive Data Storytelling
- UX-Driven Dashboard Design

---

## Tools

`Microsoft Power BI` `DAX` `HR Analytics` `Workforce Planning`

---

*Portfolio project. Company and employee data are fictional.*
