# VELOOP Rewards — User Behaviour & Engagement Intelligence

> **Project type:** Product Analytics / User Behaviour / Engagement Intelligence  
> **Dataset:** Fictional / simulated internship dataset  
> **Project status:** In progress  
> **Primary tools:** Microsoft Excel; SQL and Power BI are planned for subsequent analysis and dashboard development.

## Project Overview

This project analyses a simulated rewards-platform dataset to understand how users move from registration to product activity, how they use individual features, and what patterns are associated with repeat engagement.

The aim is to turn raw user, session, event, task and activity records into structured analysis that could help a product team investigate activation, engagement, feature adoption, drop-offs and opportunities for improvement.

**Data authenticity note:** The supplied data is fictional/simulated. All counts, rates, patterns and observations produced by this project describe only the provided synthetic sample. They must not be interpreted as actual VELOOP customer behaviour, production performance or official VELOOP metrics.

## Project Objectives

- Inspect the supplied datasets and document data-quality issues.
- Reconstruct the simulated user lifecycle from registration to regular engagement.
- Measure activation and conversion between lifecycle stages.
- Analyse session frequency, duration and interaction volume.
- Measure feature usage, adoption, completion and repeat usage.
- Segment users using measurable behavioural rules.
- Develop an analyst-defined engagement score.
- Investigate daily, time-based, device, acquisition-source, journey and retention patterns where the data supports them.
- Identify behavioural friction points and propose evidence-based product investigations.

## Dataset Overview

The project brief describes the following simulated data areas. The actual workbook's sheet names and available fields should be treated as the source of truth.

| Data area | Typical contents | Main analytical use |
|---|---|---|
| User Master | User ID, registration timestamp, acquisition source, device, account and onboarding details | User population, registration cohorts and user attributes |
| Session Log | Session ID, user ID, start/end timestamps, duration and session attributes | Session frequency, duration and repeat sessions |
| Feature Event Log | Event ID, user ID, session ID, event timestamp, feature name, event name and status | Feature interactions, event sequences and adoption |
| Daily User Activity | User ID, activity date, session/event/feature counts and activity indicators | Active days and daily engagement patterns |
| Task Activity | Task/activity ID, user ID, task timestamps, status and reward status | Task starts, completions and task outcomes |
| Engagement Milestones | User ID, milestone type, milestone timestamp and source event | User progression and milestone analysis |

Only fields actually present in the supplied workbook are used. Where a required field is unavailable, the limitation should be documented rather than inferred or fabricated.

## Work Package Progress

The following status reflects the work completed so far in the Excel workbook. Individual metrics and formulas should still be checked as part of final quality assurance.

| Work Package | Analysis | Status |
|---|---|---|
| A | Data Understanding & Validation | Completed |
| B | User Lifecycle Analysis | Completed |
| C | Activation Analysis | Completed |
| D | Session Behaviour Analysis | Completed |
| E | Feature Usage Analysis | Completed |
| F | Feature Adoption | Completed |
| G | User Engagement Segmentation | Completed |
| H | Engagement Score | Pending / in progress |
| I onward | Daily and time-based behaviour, user comparisons, device/acquisition analysis, journeys, drop-off, retention, anomaly analysis and final reporting | Planned |

## Preliminary Results Recorded So Far

These values were calculated during the current analysis and should be revalidated against the final workbook before being used in a presentation or final report.

| Metric | Preliminary result | Definition / caveat |
|---|---:|---|
| Average time to first recorded session | 16.12 days | Registration timestamp to earliest recorded session start; used as a proxy for first login because no explicit login event was found in the Feature Event sheet inspected so far. |
| Average time to first feature interaction | 16.35 days | Registration timestamp to earliest recorded feature event. |
| Average time to first meaningful activity | 19.52 days | Based on an analyst-defined list of meaningful event names; the definition and event mapping must be documented and validated. |
| Activated users | 439 users | Users whose first meaningful activity occurred within 7 days of registration, using the working activation definition adopted in the analysis. |

These are preliminary synthetic-data results, not official product KPIs. Average-time metrics apply to users with valid timestamps included in the calculation; the denominator and exclusions should be recorded in the final KPI catalogue.

## Key Definitions and Methodology

### User lifecycle

The lifecycle analysis follows the stages described in the project brief:

1. Registration
2. First login / first recorded session
3. First feature interaction
4. First meaningful activity
5. Repeated activity
6. Multi-feature usage
7. Regular engagement

Where an explicit login event is absent, the earliest recorded session start is used only as a documented proxy for first login. It should not be represented as a confirmed login event.

### Meaningful activity

Meaningful activity is an analyst-defined concept for this project. The current working event mapping includes substantive actions such as task/mission completion, reward claims, badge earning, referral sharing, and other completed or participatory actions present in the event log. The final report should list the exact included event names and explain why they represent meaningful participation. Views, opens and starts should not automatically be treated as completed meaningful activity.

### Activation

The current working activation definition is: a simulated user who performs at least one defined meaningful activity within 7 days after registration. The 7-day window is an analytical assumption selected for this analysis, not an official VELOOP rule.

### Engagement segmentation

User segments are based on measurable behavioural variables such as active days, repeat activity, feature diversity and event frequency. Thresholds are analytical choices and should be documented, tested and justified using the dataset. Segment definitions should be mutually exclusive if they are used to create a distribution whose percentages sum to 100%.

### Feature adoption

Feature analysis distinguishes five concepts:

- **Exposure:** the user encountered or opened a feature.
- **Adoption:** the user actually used or started an activity in the feature.
- **Completion:** the user completed the relevant activity.
- **Repeat adoption:** the user returned to use the same feature again later.
- **Usage depth:** the number or frequency of uses.

Event names must be mapped to these stages carefully. A suffix-based mapping alone is not sufficient if the event's meaning is ambiguous.

## Tools and Technologies

| Tool | Use | Status |
|---|---|---|
| Microsoft Excel | Dataset inspection, validation, formulas, lifecycle metrics, session and feature analysis, segmentation | In use |
| SQL / MySQL | Recreate and extend analysis using queries, joins, aggregations and analytical transformations | Planned |
| Power BI | Build interactive dashboards and communicate key findings | Planned |

## Repository Structure

The repository is intended to use the following structure. Files should be added as they are completed; do not include confidential information or raw data unless redistribution is explicitly permitted.

```text
VELOOP-User-Behavior-Engagement-Analysis/
├── README.md
├── data/
│   └── README.md                 # Dataset description; raw data omitted unless permitted
├── excel/
│   └── VELOOP_Analysis.xlsx      # Analysis workbook (add when ready)
├── sql/
│   └── README.md                 # SQL scripts (to be added)
├── power-bi/
│   └── README.md                 # PBIX/dashboard files (to be added)
└── reports/
    ├── dataset-validation-report.md
    └── project-progress-report.md
```

## Planned Next Steps

- Complete the analyst-defined engagement score and document its components, weights, normalization and limitations.
- Analyse daily engagement patterns and time-of-day behaviour where timestamps support it.
- Compare new and returning users, devices/platforms and acquisition sources.
- Reconstruct common feature journeys and behavioural drop-off points.
- Analyse repeat engagement, streak/progression, cohorts and return behaviour where supported by the data.
- Investigate behavioural anomalies and quantify the impact of data-quality issues.
- Produce at least 15 evidence-based behavioural findings, a product friction register, product opportunity register and at least 5 proposed experiment hypotheses.
- Build the dashboard, KPI catalogue and final project report.
- Reproduce selected analyses in SQL and develop the interactive Power BI dashboards.

## Data Limitations and Responsible Interpretation

- The dataset is simulated and is not a representation of the real VELOOP user population.
- Synthetic activity patterns cannot establish actual production retention, adoption, revenue or growth.
- Observed associations do not establish causation.
- Missing identifiers, timestamps, incomplete event sequences and duplicate records can affect derived metrics.
- Some behavioural concepts (such as meaningful activity, activation and high-frequency usage) require explicit analyst definitions.
- Findings should be expressed as observations about the simulated dataset, with denominators, exclusions and limitations clearly stated.

## Final Deliverables

The planned final package includes:

- Dataset Validation Report
- User Lifecycle and Activation Analysis
- Session Behaviour and Feature Usage Analysis
- Feature Adoption and Engagement Segmentation
- Engagement Score and cohort/retention analyses
- Behavioural findings and drop-off analysis
- Product Friction and Opportunity Registers
- Dashboard(s) and KPI Catalogue
- Proposed experiment hypotheses and event-tracking gaps
- Final User Behaviour & Engagement Intelligence Report

---

**Project note:** This repository documents an internship learning project using simulated data. Any organisation/product references provide context only and do not imply access to production systems or endorsement of the analysis.
