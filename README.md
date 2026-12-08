# Commercial Deal Evaluation & Scenario Simulator

An end-to-end **Google Sheets** financial modeling, data cleaning, and executive reporting solution built to evaluate **500 B2B commercial deals**, eliminate formula errors from messy raw inputs, and simulate pricing and margin impact across multiple business scenarios.

**Live Interactive Google Sheet (View Only):** [Open in Google Sheets](https://docs.google.com/spreadsheets/d/1zgcXM6XyMnx2V8l8riQEX_hqoRI-P-dlSK7d3-qYeM8/edit?usp=sharing)  
**Excel Export:** [`workbook/Commercial_Deal_Evaluation_Model.xlsx`](workbook/Commercial_Deal_Evaluation_Model.xlsx)

---

## Business Problem (Before)

The original prototype (`Broken_Prototype_Model`) suffered from four critical bottlenecks that blocked reliable commercial decision-making:

1. **Unstandardized Raw Data:** Numeric fields mixed `$`, commas, and text suffixes (`mos`), while Deal Type and Risk Level each contained **12 inconsistent spelling variants**, causing `#VALUE!` errors and miscounted totals.
2. **Unhandled Edge Cases:** Zero-revenue pilot deals triggered `#DIV/0!` errors, and deals with missing COGS (`0`) went unflagged, artificially inflating gross margins.
3. **Hardcoded Logic:** Discount rates and margin thresholds were typed directly into row-level formulas, making scenario testing slow and error-prone.
4. **Poor Scalability & Visibility:** The prototype covered only **30 rows** (with **13 rows** failing with formula errors) out of **500 deals**, and lacked an executive dashboard for deal-level inspection or regional/category rollups.

---

## Dataset

- **Source:** Simulated B2B commercial pipeline dataset (`1_Raw_Deal`, **500 deals**) covering 3 service categories (`Managed Services`, `Custom Integration`, `Enterprise SaaS`), 4 regions (`APAC`, `LATAM`, `EMEA`, `North America`), deal quotes, estimated COGS, setup fees, contract durations, and risk notes.
- **Privacy:** 100% synthetic/mock client data — safe for public portfolio review.

---

## Tools & Formulas Used

- **Platform:** Google Sheets (exported to `.xlsx` for offline viewing)
- **Data Cleaning & Standardization:** `REGEXREPLACE`, `REGEXMATCH`, `IFS`, `LOWER`, `TRIM`, `VALUE`, `TO_TEXT`, `IFERROR`
- **Dynamic Modeling & Lookups:** `XLOOKUP`, centralized assumptions table (`3_Assumptions_Lookup`)
- **Executive Aggregation & Reporting:** `QUERY` (SQL-style regional aggregation), `SUMIF`, `COUNTIF`, `COUNTIFS`, dynamic Deal Inspector with custom discount override

---

## Architecture & Methodology

The workbook separates raw ingestion, transformation, assumptions, and presentation across structured tabs:

1. **`1_Raw_Deal` (Raw Layer):** Preserves untouched messy inputs (500 deals) for auditability.
2. **`2_Deal_Engine` (Transformation & Logic Layer):**
   - Strips currency symbols, commas, and text units using `REGEXREPLACE` + `VALUE`.
   - Maps **12 Deal Type variants → 3 standard categories** and **12 Risk Level variants → 3 standard tiers** (`Low`, `Medium`, `High`).
   - Applies an automated **Data Quality Flag** (`OK`, `Zero Quote`, `Missing COGs`, `Zero Quote & Cost`) that routes incomplete deals to **`Data Hold`**.
   - Pulls active scenario multipliers and risk profit haircuts dynamically via `XLOOKUP`.
3. **`3_Assumptions_Lookup` (Control Panel):**
   - **3 Scenarios:** `Conservative` (0.92x Rev / 1.08x COGS), `Base Case` (1.00x / 1.00x), `Aggressive` (1.06x / 0.95x).
   - **Risk Haircuts & Governance:** `Low` (5%, Sales Director), `Medium` (12%, VP of Operations), `High` (25%, CFO/Exec Committee).
   - **Margin Guardrails:** Target Gross Margin **35%** with a **5% Review Buffer**.
4. **`Executive Dashboard` (Presentation Layer):**
   - Portfolio KPI cards, interactive **Deal Inspector** (select any Deal Ref + test a custom discount override), Category performance table, and `QUERY`-powered Regional breakdown.
5. **`Broken_Prototype_Model` (Reference):** Kept alongside the new engine to demonstrate the before-and-after transformation.

---

## Key Insights (Conservative Scenario — 500 Deals)

- **Pipeline Scale & Reliability:** Expanded coverage from **30 deals** (13 broken rows) to **500 deals** (**16.7x scale**) with **0 formula errors**.
- **Data Quality Guardrails:** Flagged **19 anomalous deals (3.8%)** into **`Data Hold`** — **8 `Zero Quote`** pilot deals and **11 `Missing COGs`** deals — leaving **481 clean deals (96.2%)**.
- **Portfolio Financials (Conservative: 0.92x Rev / 1.08x COGS):**
  - **Total Net Revenue:** **$84.53M** (`$84,532,360`)
  - **Total Gross Profit:** **$24.06M** (`$24,063,591`) | **Portfolio Gross Margin:** **28.47%**
  - **Risk-Adjusted Profit:** **$20.76M** (`$20,762,629`)
- **Approval Mix:** **145 Approved** (29.0%) | **52 Review** (10.4%) | **284 Reject** (56.8%) | **19 Data Hold** (3.8%).
- **Category Performance:** **Managed Services** leads in profitability with **31.43%** gross margin ($8.87M profit, 58 approved), ahead of **Custom Integration** (27.99%) and **Enterprise SaaS** (25.79%).
- **Regional Performance:** **APAC** generates the highest Net Revenue (**$22.31M**, 131 deals) and Gross Profit (**$6.82M**), while **LATAM** achieves the highest average deal margin (**28.37%**).

---

## Dashboard Preview

<!-- Add a screenshot of the Executive Dashboard to images/dashboard.png and uncomment the line below -->
<!-- ![Executive Dashboard](images/dashboard.png) -->
<img width="1123" height="554" alt="image" src="https://github.com/user-attachments/assets/678408e4-ad1c-4d1c-8df9-9e0f5273ecdc" />
<img width="848" height="445" alt="image" src="https://github.com/user-attachments/assets/56121466-6985-47ef-947f-0b9ebf23880f" />

*Explore the live model directly in [Google Sheets](https://docs.google.com/spreadsheets/d/1zgcXM6XyMnx2V8l8riQEX_hqoRI-P-dlSK7d3-qYeM8/edit?usp=sharing).*

---

## Project Structure

```text
commercial-deal-evaluation-dashboard/
├── README.md
├── workbook/
│   └── Commercial_Deal_Evaluation_Model.xlsx
└── images/
```

---

## How to Use

1. Open the [Live Google Sheet](https://docs.google.com/spreadsheets/d/1zgcXM6XyMnx2V8l8riQEX_hqoRI-P-dlSK7d3-qYeM8/edit?usp=sharing) and click **File → Make a copy** to interact with it.
2. Switch the **Active Scenario** in `3_Assumptions_Lookup` (`B2`) between `Conservative`, `Base Case`, and `Aggressive` to see portfolio metrics recalculate automatically.
3. Use the **Deal Inspector** on `Executive Dashboard` to select any Deal Ref (`DL-1001` – `DL-1500`) and simulate a custom discount override.

---

## Contact

**Teetamas Prakmas** — Junior Data Analyst | Business Intelligence & Reporting  
- **GitHub:** [github.com/TeetamasP](https://github.com/TeetamasP)  
- **LinkedIn:** [linkedin.com/in/teetamas-prakmas](https://linkedin.com/in/teetamas-prakmas)  
- **Email:** p.teetamas@gmail.com
