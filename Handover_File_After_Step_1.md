THE GREEN SOVEREIGNTY PARADOX
Complete Project Handover Summary for a New Chat

Purpose: This document consolidates our project discussions, dataset collection, preparation decisions, dashboard requirements and remaining work. It is intended to be copied into another Copilot conversation so the project can continue without repeating earlier discussions.

Scope: Data analytics, Tableau Prep, Tableau Desktop, financial analysis and strategic investment recommendations. Machine learning implementation is excluded.

1. Project Overview
Project Title

The Green Sovereignty Paradox: India's Energy Security, Carbon Neutrality and Sustainable Investment Opportunities

Central Problem

India faces a strategic challenge:

How can India strengthen its energy security, reduce dependence on imported fossil fuels, achieve its net-zero emissions target by 2070 and attract financially sustainable investments?

Expanding renewable capacity alone does not solve every problem.

India must also consider:

Electricity demand and supply reliability.
Fossil fuel import dependence.
Renewable electricity generation and utilization.
Transmission infrastructure and energy storage.
Electricity market prices.
Technology investment costs.
Financial strength of energy companies.
Carbon reduction and long-term sustainability.
Main Project Objective

Develop an evidence-based investment assessment that identifies:

Which energy technologies India should prioritize.
Which states offer promising renewable investment opportunities.
Which companies have the financial and operational capabilities to support expansion.
Which investments could improve energy independence.
Which opportunities offer a reasonable balance between financial feasibility, carbon reduction and implementation risk.
Technologies Under Consideration
Solar energy
Wind energy
Battery Energy Storage Systems (BESS)
Pumped hydro storage
Green hydrogen
Nuclear energy

Coal, petroleum and natural gas are included primarily to assess India's existing energy dependence and transition challenges.

2. Tools and Project Requirements
Tool	Purpose	Priority
Tableau Prep Builder	Cleaning, restructuring, joining and preparing datasets	Primary
Tableau Desktop	Interactive dashboards and visual analytics	Primary
Excel	Financial analysis, source tables and supporting calculations	Supporting
Python / pandas	Additional cleaning or calculations when necessary	Optional
SQL	Data validation and analysis if required	Optional
GitHub	Project documentation and portfolio presentation	Final documentation
Important User Requirements
Work one step at a time.
Avoid unnecessary dataset downloads.
Reuse the datasets already collected.
Avoid duplicate information.
Prioritize Tableau Prep and Tableau Desktop.
Preserve original values and measurement units.
Make transformations understandable and traceable.
Build five dashboards.
Complete the project efficiently because time and data accessibility are limited.
Do not introduce machine learning implementation.
3. Final Dashboard Architecture

The project will contain five dashboards.

Dashboard	Name	Primary Objective
1	Energy Security & Carbon Neutrality	Evaluate India's current energy situation
2	Competitive Landscape & Infrastructure	Identify infrastructure gaps and development opportunities
3	Investment Opportunities & Financial Analysis	Compare technology economics and investment requirements
4	Company Financial Performance	Evaluate company financial strength and renewable capabilities
5	Sustainable Investment Roadmap	Recommend investment priorities based on findings from the first four dashboards

The fifth dashboard is the final strategic outcome of the project.

4. Dataset Collection: Current Status

Initial dataset collection has been completed.

The files are organized under:

Green Synergy Paradox/raw_data/

The four data sections are:

Energy Security & Carbon Neutrality
Competitive Landscape & Infrastructure
Investment Opportunities & Financial Analysis
Company Financial Reports

Some original datasets were downloaded directly from official sources. Others were obtained from GitHub research repositories or extracted from published reports.

Several datasets have already been cleaned and converted into Tableau-friendly Excel workbooks.

Important distinction: Initial data collection is complete, but final data integration, unit standardization and dashboard-specific transformations are not.

5. SECTION A: Energy Security & Carbon Neutrality
Objective

Understand India's current energy infrastructure, fossil fuel dependence, renewable transition and electricity-system challenges.

Final Files Available
File	Contents	Purpose
Energy_Security_Carbon_Tableau_Prep.xlsx	Electricity indicators, national daily demand, fossil fuel reserves and renewable potential	Analyze energy security and carbon-neutrality indicators
India_RE_Research_Tableau_Curated.xlsx	Electricity prices, curtailment, storage, transmission and demand research	Understand renewable integration challenges
MNRE_Statewise_RE_Capacity_Aug_Nov_2026.xlsx	State-wise monthly renewable installed capacity	Analyze renewable infrastructure
PPAC_Consolidated_Tableau_Ready.xlsx	Monthly petroleum imports and exports	Examine petroleum trade dependence
data_dictionary.xlsx	Supporting field descriptions	Reference during data preparation
5.1 Ember Electricity Dataset

Original source:

https://ember-energy.org/data/india-electricity-data/

Original file:

india_yearly_full_release_long_format.csv

The dataset was incorporated into:

Energy_Security_Carbon_Tableau_Prep.xlsx

Relevant Data
Country
State
Year
Category
Subcategory
Variable
Unit
Value
Year-over-year absolute change
Year-over-year percentage change

The prepared Ember_Annual sheet contains approximately 17,055 records.

Why It Is Needed

This dataset supports analysis of:

India's electricity generation mix.
Renewable versus conventional electricity.
Historical generation trends.
Electricity-sector emissions, where reported.
Carbon intensity, where reported.
Energy transition progress.
Important Consideration

Ember contains multiple categories and measurement units.

The Category, Variable and Unit fields must be used when selecting indicators.

Different indicators must not be added together simply because they share the same Value column.

5.2 NLDC Electricity Demand and Grid Data

Source: National Load Despatch Centre-related electricity datasets.

Previously identified Kaggle source:

https://www.kaggle.com/datasets/halcyonvector/india-power-grid-nldc-daily-psp-reports

Original Tables
Table	Information
study_1_daily	Daily demand, shortages and generation-related indicators
study_1_hourly	Hourly national and regional electricity demand
study_2_scada	Grid frequency, demand, generation and operational measurements
study_2_states	State-level electricity data

These were provided in:

Ember and NLDC datasets.xlsx

The consolidated Tableau Prep workbook includes:

NLDC_Daily_National

This contains approximately 2,843 daily records.

Why It Is Needed

The NLDC data helps answer:

How much electricity does India require?
How does demand fluctuate?
Where do supply shortages occur?
What are the challenges of maintaining grid reliability?
Important Consideration

The hourly, SCADA and state-level tables were not fully copied into the smaller consolidated workbook.

The original Ember and NLDC datasets.xlsx should be retained if detailed grid analysis becomes necessary.

5.3 MoSPI Energy Statistics

Source: Ministry of Statistics and Programme Implementation.

Catalogue:

https://esankhyiki.mospi.gov.in/catalogue-main/catalogue?page=1&search=&product=Energy+Statistics+India&rowsPerPage=10

Tables Collected
Table	Information	Purpose
1.1	State-wise coal reserves	Domestic fossil fuel availability
1.2	State-wise lignite reserves	Conventional energy resources
1.3	State-wise crude oil and natural gas reserves	Domestic resource availability
1.4	State-wise renewable energy potential	Renewable expansion opportunities

Table 1.4 direct source:

https://api.mospi.gov.in/api/esankhyiki/file/download/datacatalogue/EnergyStatisticsIndia/2025/1.4.xlsx

Prepared Sheets
MoSPI_RE_Potential
MoSPI_Coal_Lignite
MoSPI_Oil_Gas_Reserves
Why It Is Needed

These tables help distinguish:

Resources already available versus potential opportunities for future development.

For example:

A state may have considerable solar potential but relatively limited installed solar capacity.

This could indicate an opportunity worth investigating.

However, resource potential does not automatically mean that a project is commercially feasible.

Remaining Gap

Historical domestic energy production and consumption are not adequately covered.

Previously recommended:

MoSPI Table 3.1: Year-wise Production of Primary Energy Resources

This is useful but not essential for beginning the dashboards.

5.4 MNRE Renewable Installed Capacity

Source: Ministry of New and Renewable Energy.

Four monthly PDFs were provided and consolidated.

Reporting Period

August–November 2026.

Prepared File

MNRE_Statewise_RE_Capacity_Aug_Nov_2026.xlsx

Main Fields
Reporting date
State / Union Territory
State LGD code
Technology group
Technology
Installed capacity in MW
Source file
Why It Is Needed

The dataset supports:

State-wise renewable capacity comparisons.
Technology-wise installed capacity.
Recent renewable infrastructure expansion.
Solar versus wind capacity comparisons.
Important Consideration

Installed capacity is a month-end snapshot.

It must not be summed across reporting months.

For example, adding August and September capacity would double-count infrastructure that existed in both months.

5.5 PPAC Petroleum Imports and Exports

Source: Petroleum Planning & Analysis Cell.

https://ppac.gov.in/import-export?hl=en-IN

Original Data

Four financial-year sheets were provided.

They were consolidated into:

PPAC_Consolidated_Tableau_Ready.xlsx

Prepared Data
April 2023 to November 2026.
44 reported months.
Product-wise imports and exports.
Chronological month alignment.
Long-format trade data.
Important Fields
Date
Fiscal year
Calendar year
Month
Flow
Category
Product
Quantity
Why It Is Needed

This dataset supports:

Crude oil import trends.
Petroleum product imports and exports.
Net petroleum import trends.
Product-level trade analysis.
Limitation

Petroleum imports alone cannot establish India's complete energy import-dependence ratio.

Domestic production and consumption would be required for a fuller assessment.

5.6 India Renewable Power Research

GitHub repository:

https://github.com/insightLegion/india-renewable-power-research/blob/main/README.md

Original Workbook

india_re_curtailment_data.xlsx

The repository contains research datasets related to India's renewable electricity system.

Prepared File

India_RE_Research_Tableau_Curated.xlsx

Eighteen analytical tables were selected.

Selected Tables
Dataset	Information	Purpose
RE_Pipeline_Targets	Renewable project pipelines and targets	Expansion analysis
Storage_Capacity	Energy storage infrastructure	Storage readiness
Storage_Policy	Storage-related policies	Regulatory context
Curtailment_Trends	Renewable curtailment over time	Renewable utilization
Curtailment_Reasons	Reasons for curtailment	Infrastructure risks
Curtailment_Daily	Daily curtailment	Operational analysis
Demand_Monthly	Monthly electricity demand	Demand analysis
Demand_Hourly	Hourly electricity demand	Demand fluctuations
Demand_Projections	Future demand estimates	Infrastructure planning
Prices_Monthly	Monthly electricity prices	Market economics
Prices_Daily	Daily electricity prices	Price volatility
Near_Zero_Prices	Very low electricity prices	Revenue risk
Near_Zero_Hour	Low-price patterns by hour	Time-of-day analysis
Grid_Constraints	Grid limitations	Infrastructure bottlenecks
Market_Congestion	Electricity market congestion	Transmission risks
RE_Transmission_Plans	Transmission expansion plans	Future infrastructure
Transmission_Capacity	Transmission capacity	Grid development
RE_TGNA_Margin	Transmission access margins	Network availability
Why It Is Needed

This dataset explains why increasing renewable capacity does not automatically guarantee reliable electricity supply.

Renewable generation can face:

Curtailment.
Transmission bottlenecks.
Demand mismatches.
Storage shortages.
Electricity price volatility.

These factors also affect investment attractiveness.

Important Consideration

Some data is derived from research calculations rather than directly reported official observations.

Use the repository's source register and methodology when presenting findings.

6. SECTION B: Competitive Landscape & Infrastructure
Objective

Understand India's power infrastructure, leading project owners and renewable development opportunities.

Final Files
File	Contents
GIPT_India_Competitive_Landscape_Tableau.xlsx	Power plant ownership, capacity, technology and project pipeline
State-wise renewable potential workbook	Solar, wind, hydro and biomass potential
6.1 Global Integrated Power Tracker

Official source:

https://globalenergymonitor.org/projects/global-integrated-power-tracker

A previously suggested GitHub mirror was unavailable.

The dataset was subsequently obtained through Global Energy Monitor's GitHub repository:

https://github.com/GlobalEnergyMonitor/gipt-dashboard

Original Workbook

Global Integrated Power August 2026.xlsx

Prepared File

GIPT_India_Competitive_Landscape_Tableau.xlsx

Coverage

Approximately:

8,305 India-specific power-unit and project-phase records.
5,770 operating records.
1,348 development-pipeline records.

These are unit/phase records, not necessarily distinct power plants.

Prepared Sheets
Sheet	Purpose
India_All_Units	Complete India-specific records
Operating_Units	Existing power infrastructure
Project_Pipeline	Upcoming projects
Company_Technology	Company-wise technology comparisons
Technology_Status	Capacity by technology and project status
Read_Me	Definitions and limitations
Why It Is Needed

The dataset supports:

Company-wise power capacity.
Renewable versus conventional infrastructure.
Operational versus upcoming projects.
Technology-wise project pipelines.
State-wise infrastructure distribution.
Important Consideration

Do not add GIPT capacity to MNRE installed capacity.

Both datasets may describe overlapping infrastructure.

6.2 State-wise Renewable Potential

Source: MoSPI Table 1.4.

This dataset overlaps with the renewable potential information already prepared under Energy Security.

It is intentionally reused for infrastructure analysis.

Why It Is Needed

Combining renewable potential with existing infrastructure can help identify:

States with significant development potential.
Regions with limited existing infrastructure.
Technology-specific expansion opportunities.
Recommended Approach

Use MoSPI potential and GIPT capacity as separate tables.

Standardize state names and technology categories before comparing them.

7. SECTION C: Investment Opportunities & Financial Analysis
Objective

Compare technology economics, capital requirements and investment risks.

Final File

Investment_Benchmarks_Tableau_Starter.xlsx

Main Sources

IRENA Renewable Power Generation Costs:

https://testing.irena.org/Publications/2025/Jun/Renewable-Power-Generation-Costs-in-2024

RMI Green Hydrogen Production Pathways:

https://rmi.org/resources/green-hydrogen-production-pathways-for-india/

Ministry of Power Energy Storage Report:

https://powermin.gov.in/static/uploads/2026/08/7f83c38e4fd2aceebc0b541f071a3a39.pdf

Department of Atomic Energy nuclear project information:

https://pib.gov.in/PressReleasePage.aspx?PRID=2298859&reg=48&lang=1

Prepared Workbook Sheets
Sheet	Information	Analytical Purpose
IRENA_Cost_Trends	Renewable electricity cost trends	Solar and wind economics
RMI_Hydrogen_Benchmarks	Hydrogen production and electrolyzer costs	Hydrogen feasibility
Storage_Requirements	BESS and pumped-storage requirements	Storage investment opportunities
Nuclear_Project_Costs	Selected nuclear project costs	Nuclear capital intensity
Read_Me	Sources and limitations	Documentation
Why It Is Needed

This section compares five major investment categories:

Solar
Wind
Battery storage
Green hydrogen
Nuclear
Critical Limitation

The workbook contains published benchmarks, not complete project financial statements.

Therefore, it does not currently support defensible calculations of:

Project ROI.
NPV.
IRR.
Payback period.

These require revenue, capital expenditure, operating expenditure, financing and cash-flow assumptions.

Dashboard Recommendation

Present:

Technology cost comparisons.
Investment requirements.
Financial feasibility considerations.
Technology-specific risks.

Avoid ranking unlike cost measures directly.

For example, solar electricity cost per kWh cannot be directly compared with hydrogen production cost per kilogram.

8. SECTION D: Company Financial Reports
Objective

Evaluate the financial strength and operational capabilities of major companies participating in India's energy transition.

Final File

Company_Financials_Tableau_Starter.xlsx

Companies Included
Company	Main Relevance
Adani Green Energy	Solar, wind and hybrid renewable projects
Tata Power	Renewable generation, storage and electricity distribution
Reliance Industries	New energy investments and manufacturing
NTPC Green Energy	Renewable power generation and development
JSW Energy	Power generation, storage and hydrogen
ReNew	Renewable generation and associated infrastructure
Financial Coverage

Selected FY2024–25 and FY2025–26 financial metrics.

Prepared Sheets
Sheet	Contents
Financial_Metrics_Long	Revenue, EBITDA, profit and selected CAPEX indicators
Energy_Specific	Renewable-specific financial and operational indicators
Source_Register	Supporting disclosures
Data_Gaps	Missing financial information
Read_Me	Definitions and limitations
Why It Is Needed

The dataset helps evaluate:

Financial scale.
Profitability.
Financial performance trends.
Renewable operational capabilities.
Potential execution capacity.
Important Limitations

Not all companies have equivalent reporting structures.

For example:

Reliance is a diversified conglomerate.
Adani Green focuses on renewable energy.
Tata Power operates several electricity businesses.
ReNew uses IFRS reporting.

Therefore:

Consolidated company revenue should not be treated as renewable-business revenue.

Likewise, company profitability does not automatically establish the profitability of a particular renewable project.

9. Data Standardization and Normalization

This is an important remaining task.

The datasets have been partially cleaned and structured, but they are not completely standardized or normalized across all four sections.

Recommended Standard Units
Measurement	Recommended Unit
Installed capacity	MW
Electricity generation	GWh
Peak electricity demand	MW
Electricity consumption	GWh
Carbon emissions	MtCO₂
Carbon intensity	gCO₂/kWh
Financial figures	₹ crore
Electricity tariffs	₹/kWh
Hydrogen production cost	₹/kg or USD/kg, consistently
Investment cost	₹ crore/MW where appropriate
Three Different Operations

1. Cleaning

Correct missing values, duplicates, data types and inconsistent names.

2. Standardization

Align units, dates, states, technologies and financial reporting definitions.

3. Normalization

Convert comparable indicators to a common scale for investment scoring.

Important Decision

Do not normalize every dataset to 0–100.

Dashboards 1–4 should primarily display actual values in meaningful units.

Normalization is mainly required for Dashboard 5.

10. Dashboard Development Requirements
Dashboard 1: Energy Security & Carbon Neutrality
Main Question

Where does India stand in terms of energy security and decarbonization?

Recommended Visualizations
Visualization	Purpose
Electricity generation mix	Compare conventional and renewable sources
Historical generation trends	Analyze changes over time
Emissions and carbon intensity trends	Assess decarbonization
Petroleum imports versus exports	Examine trade exposure
State-wise renewable capacity	Identify renewable infrastructure leaders
Electricity demand and shortages	Evaluate supply reliability
Recommended Filters
Year
State
Energy source
Technology
Reporting period
Dashboard 2: Competitive Landscape & Infrastructure
Main Question

Which companies and regions are best positioned for renewable infrastructure expansion?

Recommended Visualizations
Visualization	Purpose
Top companies by operational capacity	Compare major infrastructure owners
Renewable versus conventional capacity	Compare technology portfolios
Operational versus planned projects	Evaluate development pipelines
State-wise renewable potential	Identify resource-rich states
Power plant location map	Examine geographic distribution
Recommended Filters
Company
State
Technology
Project status
Dashboard 3: Investment Opportunities & Financial Analysis
Main Question

Which low-carbon technologies offer promising economics and manageable investment risks?

Recommended Visualizations
Visualization	Purpose
Renewable cost trends	Compare solar and wind economics
Hydrogen production cost comparisons	Evaluate hydrogen configurations
Storage investment requirements	Assess storage opportunities
Nuclear project costs	Evaluate capital intensity
Technology risk comparison	Summarize feasibility considerations
Important

Use clear labels distinguishing:

Historical costs.
Published projections.
Investment requirements.
Analytical assumptions.
Dashboard 4: Company Financial Performance
Main Question

Which companies demonstrate financial strength and renewable execution capabilities?

Recommended Visualizations
Visualization	Purpose
Company revenue comparison	Evaluate financial scale
EBITDA and profitability	Examine earnings performance
Year-over-year financial trends	Compare changes
Renewable operational capacity	Evaluate infrastructure capabilities
Company financial and operational comparison	Support execution-risk assessment
Important

Use filters for:

Company
Fiscal year
Metric
Reporting scope
Accounting basis

Avoid misleading comparisons between different financial definitions.

11. Dashboard 5: Sustainable Investment Roadmap
Final Project Objective

Answer:

Where should India prioritize energy investment to improve energy security, reduce carbon emissions and achieve financially sustainable outcomes?

This dashboard combines insights from all four analytical sections.

Proposed Investment Evaluation Framework
Factor	Weight
Carbon reduction potential	30%
Energy security improvement	25%
Economic attractiveness	20%
Infrastructure feasibility	15%
Financial and execution risk	10%
Total	100%

These are proposed project-specific weights, not official investment criteria.

Proposed Dashboard Components
Visualization	Purpose
Technology opportunity matrix	Compare investment technologies
State investment opportunity map	Identify promising locations
Investment risk matrix	Evaluate financial and infrastructure risks
Company capability comparison	Identify potential execution partners
Investment priority ranking	Present the final recommendation
Recommended Scoring Approach

Each factor should be assessed on a consistent scale, such as 0–100.

For positively oriented indicators:

Score=Value−MinMax−Min×100Score = \frac{Value-Min}{Max-Min}\times100

For negatively oriented indicators, such as cost or risk:

Score=Max−ValueMax−Min×100Score = \frac{Max-Value}{Max-Min}\times100

If all observations have the same value, the indicator should be flagged as non-discriminating rather than divided by zero.

Weighted Opportunity Score
Opportunity Score=0.30(Carbon)+0.25(Energy Security)+0.20(Economics)+0.15(Feasibility)+0.10(Risk Score)\begin{aligned} Opportunity\ Score ={}& 0.30(Carbon)\\ &+0.25(Energy\ Security)\\ &+0.20(Economics)\\ &+0.15(Feasibility)\\ &+0.10(Risk\ Score) \end{aligned}

The risk score must be oriented so that higher means lower risk.

Important Requirements
Use actual data wherever possible.
Document every scoring assumption.
Distinguish measured indicators from qualitative judgments.
Do not invent missing investment returns.
Do not treat a high score as a guaranteed investment outcome.
Consider sensitivity analysis using alternative weights.

The final recommendation should explain why an opportunity ranks highly, not merely display a score.

12. Recommended Tableau Data Architecture

Do not merge every dataset into one large table.

The datasets have different reporting frequencies and levels of detail.

Recommended Analytical Tables
Analytical Table	Primary Source	Granularity
Electricity generation and emissions	Ember	Annual, state and energy source
Electricity demand	NLDC	Daily or hourly
Petroleum trade	PPAC	Monthly and product
Renewable installed capacity	MNRE	Monthly, state and technology
Renewable potential	MoSPI	State and technology
Fossil fuel reserves	MoSPI	State/region and resource
Electricity prices and curtailment	Renewable research	Daily or monthly
Power infrastructure	GIPT	Plant unit/project phase
Technology investment benchmarks	IRENA, RMI and government reports	Technology and reporting period
Company financials	Company disclosures	Company, fiscal year and metric
Recommended Relationships

Use standardized dimensions where appropriate:

Date
Year
State
Technology
Company

However, shared dimensions do not automatically justify joining tables.

For example:

A monthly MNRE capacity record should not be directly joined to every daily NLDC record for the same month.

Doing so could duplicate capacity values.

Recommended Method

Use Tableau Prep to create dashboard-specific outputs.

Then use Tableau Desktop relationships or separate data sources where appropriate.

13. Recommended Remaining Workflow
Step 2: Tableau Prep Data Preparation

Begin with Dashboard 1.

Tasks
Connect the prepared Excel files.
Identify the fields required for the dashboard.
Standardize date formats.
Standardize state names.
Standardize technology categories.
Verify measurement units.
Check missing values.
Identify duplicate records.
Preserve source information.
Export dashboard-specific analytical tables.

Deliverable: Tableau Prep workflows and clean analytical outputs.

Step 3: Build Dashboard 1

Use:

Ember electricity indicators.
NLDC demand data.
PPAC petroleum trade.
MNRE renewable capacity.
Selected renewable research indicators.

Build the first dashboard and verify the calculations before moving on.

Step 4: Build Dashboard 2

Use:

GIPT India power infrastructure.
MoSPI renewable potential.

Standardize state and technology fields.

Develop infrastructure, ownership and project-pipeline visualizations.

Step 5: Build Dashboard 3

Use:

Investment_Benchmarks_Tableau_Starter.xlsx

Compare published technology economics.

Do not calculate unsupported ROI or IRR.

Step 6: Build Dashboard 4

Use:

Company_Financials_Tableau_Starter.xlsx

Create financial comparisons using compatible metrics and clearly labeled reporting scopes.

Step 7: Build Dashboard 5

Create a separate investment opportunity scoring table.

Use findings from the first four dashboards.

Document:

Indicators.
Weights.
Normalization.
Missing data.
Risk assumptions.
Final recommendations.
14. Final Deliverables
Deliverable	Description
Dashboard 1	Energy Security & Carbon Neutrality
Dashboard 2	Competitive Landscape & Infrastructure
Dashboard 3	Investment Opportunities & Financial Analysis
Dashboard 4	Company Financial Performance
Dashboard 5	Sustainable Investment Roadmap
Tableau Prep workflows	Data preparation and transformation logic
Tableau packaged workbook	Interactive dashboard presentation
README	Project overview, methodology, datasets and limitations
Final presentation	Business findings and strategic recommendations
15. Data Limitations to Acknowledge

The project should explicitly recognize these limitations.

Limitation	Impact
Domestic fossil fuel production and consumption are incomplete	Limits comprehensive import-dependence analysis
MNRE monthly capacity covers only August–November 2026	Limits long-term analysis using MNRE alone
Some renewable research data is derived	Requires methodology and source verification
Electricity prices vary by market and contract	Market prices do not equal every project's realized revenue
Investment benchmarks use different units	Prevents direct comparison without appropriate interpretation
Project-level cash flows are unavailable	Prevents defensible ROI, NPV and IRR calculations
Company financial reporting differs	Limits direct cross-company comparisons
Some sources contain overlapping infrastructure	Creates double-counting risk

These limitations do not prevent completion of the dashboards, but they affect how strongly the conclusions can be stated.

16. Overall Presentation Narrative
Opening

The Green Sovereignty Paradox examines India's challenge of strengthening energy security while transitioning toward a low-carbon economy.

The project combines electricity statistics, fossil fuel dependence, renewable infrastructure, investment cost benchmarks and company financial performance.

Through five Tableau dashboards, we investigate India's current energy situation, identify infrastructure and technology opportunities, assess financial capabilities and develop a sustainable investment roadmap.

Dashboard Storyline
Stage	Narrative
1. Current Situation	Understand India's energy challenges
2. Infrastructure	Identify development opportunities
3. Economics	Evaluate technology costs and feasibility
4. Companies	Assess financial and operational capabilities
5. Recommendation	Identify sustainable investment priorities
Final Intended Outcome

The project should provide a reasoned answer to:

Which combinations of technology, location and execution capability offer promising opportunities to improve India's energy security while reducing carbon emissions and maintaining financial sustainability?

17. Instructions for the Next Copilot Conversation

Copy the following section into a new chat:

I am continuing my data analytics case study titled The Green Sovereignty Paradox, focused on India's energy security, carbon neutrality and sustainable investment opportunities.

Initial data collection is complete. I have organized the project into four sections:

Energy Security & Carbon Neutrality
Competitive Landscape & Infrastructure
Investment Opportunities & Financial Analysis
Company Financial Reports

The main prepared files are:

Energy_Security_Carbon_Tableau_Prep.xlsx
India_RE_Research_Tableau_Curated.xlsx
MNRE_Statewise_RE_Capacity_Aug_Nov_2026.xlsx
PPAC_Consolidated_Tableau_Ready.xlsx
GIPT_India_Competitive_Landscape_Tableau.xlsx
MoSPI state-wise renewable potential workbook
Investment_Benchmarks_Tableau_Starter.xlsx
Company_Financials_Tableau_Starter.xlsx

The sources include Ember, NLDC, MNRE, MoSPI, PPAC, Global Energy Monitor, IRENA, RMI, Ministry of Power, Department of Atomic Energy and company financial disclosures.

Project requirement: Build five Tableau dashboards:

Energy Security & Carbon Neutrality
Competitive Landscape & Infrastructure
Investment Opportunities & Financial Analysis
Company Financial Performance
Sustainable Investment Roadmap

The fifth dashboard must synthesize the previous four to identify investment priorities based on carbon reduction, energy security, economics, infrastructure feasibility and risk.

Important instructions:

Prioritize Tableau Prep Builder and Tableau Desktop.
Work one step at a time.
Use existing datasets wherever possible.
Avoid unnecessary downloads and duplicate records.
Standardize dates, states, technologies and units.
Preserve original reported values.
Do not combine incompatible measures.
Use actual values in Dashboards 1–4.
Normalize appropriate indicators only for Dashboard 5.
Do not invent missing financial information.
Clearly document assumptions and limitations.
Exclude machine learning implementation.

Current stage: Step 1, data collection, is complete. Step 2 is data preparation in Tableau Prep Builder.

Start with the Energy Security & Carbon Neutrality dashboard. Guide me through selecting, cleaning, standardizing and preparing the necessary fields before building the visualizations.

Keep the instructions practical, concise and beginner-friendly, and complete one step before moving to the next.

Final Project Status
Project Component	Status
Project objectives and scope	✅ Defined
Dataset identification	✅ Completed
Initial data collection	✅ Completed
Preliminary data cleaning	✅ Partially completed
Tableau-ready source workbooks	✅ Available
Cross-dataset unit standardization	⏳ Pending
Dashboard-specific data preparation	⏳ Pending
Dashboards 1–4	⏳ Not started
Dashboard 5 investment scoring	⏳ Not started
Final presentation and README	🟡 Documentation drafted
Recommended Immediate Next Step

Begin Step 2 with the Ember_Annual sheet in Energy_Security_Carbon_Tableau_Prep.xlsx.

Identify the electricity-generation and emissions indicators, confirm their units and prepare the first Tableau analytical output.

This will establish a reliable foundation for Dashboard 1 and provide a repeatable preparation method for the remaining dashboards.

The key project principle is to prioritize accurate, defensible insights over collecting more data or introducing unnecessary complexity.