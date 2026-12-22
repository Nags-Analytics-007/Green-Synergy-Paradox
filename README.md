# Green-Synergy-Paradox
# Green Synergy Paradox

## Dataset Overview and Dashboard Presentation Guide

**Project objective:** Evaluate India's energy security, carbon-neutrality progress, infrastructure readiness, technology economics and company capabilities to identify sustainable investment priorities.

The project uses **four data sections** to inform **five Tableau dashboards**. The fifth dashboard synthesizes findings from the first four rather than introducing a separate raw dataset.

> **Data interpretation:** These are analytical datasets and published benchmarks, not a complete investment valuation model. Some reporting periods, units and accounting definitions differ and must be standardized or filtered before comparison.

---

## 1. Energy Security & Carbon Neutrality

**Objective:** Understand India's dependence on conventional energy, its renewable transition and challenges affecting energy security.

| Data File | What It Contains | How We Use It |
|---|---|---|
| `Energy_Security_Carbon_Tableau_Prep.xlsx` | Annual electricity indicators, national daily demand and shortages, fossil fuel reserves and renewable resource potential | Analyze energy mix, demand, resource availability and relevant emissions indicators |
| `India_RE_Research_Tableau_Curated.xlsx` | Electricity prices, curtailment, storage, transmission and renewable integration research | Identify grid bottlenecks, market risks and integration challenges |
| `MNRE_Statewise_RE_Capacity_Aug_Nov_2026.xlsx` | State-wise monthly installed renewable capacity, August–November 2026 | Compare installed renewable infrastructure and recent monthly changes |
| `PPAC_Consolidated_Tableau_Ready.xlsx` | Monthly petroleum imports and exports | Examine petroleum trade patterns and exposure to imports |

**Data sources:** Ember, NLDC, MoSPI, MNRE, PPAC and renewable power research.

**Presentation explanation:**

> We begin by examining India's existing energy system, including electricity generation, demand, fossil fuel dependence and renewable capacity. This establishes the gap between energy security requirements and carbon-neutrality ambitions.

**Caution:** Petroleum trade data alone does not measure India's total energy import dependence. Reserve estimates are not annual production figures. Emissions fields must be checked by metric and unit.

---

## 2. Competitive Landscape & Infrastructure

**Objective:** Identify major energy companies, existing infrastructure and potential locations for renewable development.

| Data File | What It Contains | How We Use It |
|---|---|---|
| `GIPT_India_Competitive_Landscape_Tableau.xlsx` | India-specific power units and project phases, owners, technology, capacity and status | Compare operational assets, company portfolios and development pipelines |
| State-wise renewable potential workbook (MoSPI) | Estimated solar, wind, hydro and biomass resource potential | Identify states with significant renewable development opportunities |

**Data sources:** Global Energy Monitor and MoSPI.

**Presentation explanation:**

> This section examines the companies and infrastructure supporting India's energy transition. Comparing operational projects, development pipelines and renewable resource potential helps us identify regions and technologies that may offer opportunities for investment.

**Caution:** Plant-unit records are not necessarily unique power plants. Technical renewable potential is not guaranteed commercially feasible capacity.

---

## 3. Investment Opportunities & Financial Analysis

**Objective:** Compare the economic characteristics of low-carbon energy technologies.

| Data File | What It Contains | How We Use It |
|---|---|---|
| `Investment_Benchmarks_Tableau_Starter.xlsx` | Renewable cost trends, hydrogen production economics, storage requirements and nuclear project costs | Compare technology-specific cost benchmarks, capital requirements and feasibility considerations |

**Technologies:** Solar, wind, battery energy storage systems (BESS), green hydrogen and nuclear energy.

**Data sources:** IRENA, RMI, Ministry of Power and Department of Atomic Energy.

**Presentation explanation:**

> After reviewing energy requirements and infrastructure, we assess the economics of different low-carbon technologies. Published cost benchmarks and investment requirements help us understand relative opportunities and risks.

**Caution:** LCOE, hydrogen cost per kilogram, storage investment requirements and nuclear project CAPEX are different measures. They cannot be directly ranked as equivalent investment returns. Project-level ROI, NPV and IRR have not been established.

---

## 4. Company Financial Reports

**Objective:** Assess the financial strength and operational capabilities of major participants in India's energy transition.

| Data File | What It Contains | How We Use It |
|---|---|---|
| `Company_Financials_Tableau_Starter.xlsx` | Selected FY2024–25 and FY2025–26 revenue, EBITDA, profit, capital expenditure and renewable capacity indicators | Compare financial scale, trends and execution capability, with reporting-scope filters |

**Companies covered:**

1. Adani Green Energy
2. Tata Power
3. Reliance Industries
4. NTPC Green Energy
5. JSW Energy
6. ReNew

**Data sources:** Annual reports, results releases and investor disclosures; the NTPC Green figures in the starter workbook use a reproduced directors' report and should be checked against its official filing.

**Presentation explanation:**

> This section evaluates the financial performance of major energy companies. Revenue, profitability and renewable operating capacity provide context on financial strength and potential execution capabilities.

**Caution:** Consolidated company revenue may include substantial non-renewable businesses. Gross revenue, revenue from operations and total income are not identical. ReNew reports under IFRS, and its adjusted EBITDA differs from conventional EBITDA.

---

## 5. Sustainable Investment Roadmap

**Objective:** Combine the preceding analyses to identify opportunities balancing energy security, carbon reduction, feasibility and financial sustainability.

| Evaluation Factor | Proposed Weight |
|---|---:|
| Carbon reduction potential | 30% |
| Energy security improvement | 25% |
| Economic attractiveness | 20% |
| Infrastructure feasibility | 15% |
| Financial and execution risk | 10% |
| **Total** | **100%** |

*These are proposed project-specific analytical weights, not official investment criteria. Any score should disclose its indicator definitions, normalization, assumptions and missing data.*

**Presentation explanation:**

> Our final dashboard combines findings from energy security, infrastructure, technology economics and company financial performance. A transparent evaluation framework helps identify investment priorities that could improve energy independence while supporting decarbonization and long-term sustainability.

---

## Dashboard Narrative

| Dashboard | Central Question |
|---|---|
| **1. Energy Security & Carbon Neutrality** | Where does India stand today? |
| **2. Competitive Landscape & Infrastructure** | Where are the infrastructure gaps and development opportunities? |
| **3. Investment Opportunities** | Which technologies show promising economics? |
| **4. Company Financial Performance** | Which companies demonstrate financial and operational capability? |
| **5. Sustainable Investment Roadmap** | **Where should investment be prioritized, and why?** |

### Opening Presentation Script

> The Green Synergy Paradox explores a critical challenge facing India: meeting growing energy needs while reducing carbon emissions and maintaining economic competitiveness.
>
> Our analysis combines electricity statistics, petroleum trade, renewable infrastructure, technology cost benchmarks and company financial disclosures.
>
> Through five Tableau dashboards, we move from understanding the current energy system to evaluating practical investment opportunities that balance energy security, financial feasibility and environmental sustainability.

### Analytical Flow

**Current Energy Situation → Infrastructure Opportunities → Investment Economics → Company Capabilities → Sustainable Investment Recommendations**

---

## Preparation and Data Quality Notes

- Preserve the original reported units and values. Convert units only when a comparison requires it.
- Keep annual, monthly, daily and hourly datasets at their own granularity until an explicit aggregation is defined.
- Do not sum installed-capacity snapshots across months.
- Do not add renewable capacity from MNRE to overlapping GIPT capacity records.
- Do not sum reserves with production or import quantities, or mix MW (power) with GWh/MU (energy).
- Normalize selected comparable indicators to a common scale only for the final investment scoring dashboard.
- Key remaining gaps: domestic primary-energy production and consumption, complete import-dependence ratios, project-level cash flows and consistently reported renewable-segment financials.

**Status:** Initial data collection is sufficient to begin dashboard construction. The five dashboards should clearly label limitations rather than present unsupported precision.
