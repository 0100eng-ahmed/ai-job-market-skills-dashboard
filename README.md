# AI Job Market Skills Dashboard

What do AI roles ask for that other roles do not?

A Power BI dashboard analysing **17,513 job postings across 12 countries**, collected between **September and October 2026**. It compares postings with AI-related job titles against a comparison group to show which skills, role families and experience patterns stand out.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=111827) ![DAX](https://img.shields.io/badge/DAX-217346?style=flat) ![Power Query](https://img.shields.io/badge/Power%20Query-107C41?style=flat) ![TMDL](https://img.shields.io/badge/TMDL-155E75?style=flat) ![HTML and CSS](https://img.shields.io/badge/HTML%20%26%20CSS-E34F26?style=flat&logo=html5&logoColor=white)

![AI Job Market Skills dashboard — Skills page](images/skills.png)

<p align="center"><b>LLM is the clearest differentiator:</b> it appears in 71% of AI-role postings versus 9% of comparison postings, a 62-percentage-point gap.</p>

## Download the Power BI report

> **PBIX upload pending.** The final Power BI file will be added to the repository root as `AIJobMarketSkills.pbix`. This repository currently contains the public project overview and dashboard screenshots.

Once the file is uploaded, it will be available here:

`AIJobMarketSkills.pbix`

Open the file with [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop). The report uses the HTML Content custom visual for KPI cards, so an internet connection may be required for those cards to render.

## At a glance

| **71% vs 9%** | **34%** | **6.7 vs 5.8 years** | **12** |
|:---:|:---:|:---:|:---:|
| LLM mentions in AI vs comparison postings | AI roles in engineering | Average stated experience, AI vs comparison | Countries in the sample |

The dataset contains **17,513 postings**:
- **4,261** AI-role postings
- **6,609** comparison-role postings
- **6,643** other postings outside this specific comparison

## The dashboard

The report is organised around four analysis pages, with a home page for navigation.

### 1. Overview — The job market sample

![Overview page](images/overview.png)

A high-level view of the dataset: posting volume, AI and comparison groups, role families, employer types and country distribution.

### 2. Skills — What AI roles ask for

![Skills page](images/skills.png)

LLM, Agents, Python, RAG and evaluations, and Prompting show the largest differences between AI-role and comparison postings.

### 3. Roles & Seniority — Who is being hired

![Roles and Seniority page](images/roles.png)

Compares role families, seniority and stated years of experience across the two groups. Engineering is the largest AI role family, representing **34%** of AI-role postings versus **8%** of comparison postings.

### 4. Countries — Where the postings are

![Countries page](images/countries.png)

Shows the distribution of the sampled postings and how selected skill mentions vary across the 12 countries.

## Key findings: skills

A posting is counted when its text mentions a skill. These figures measure **mentions in job postings**, not whether an employer makes that skill a mandatory requirement.

| Skill | AI roles | Comparison roles | Gap |
|---|---:|---:|---:|
| LLM | 71% | 9% | **+62 pp** |
| Agents | 46% | 5% | **+41 pp** |
| Python | 36% | 4% | **+32 pp** |
| RAG and evaluations | 31% | 1% | **+30 pp** |
| Prompting | 27% | 1% | **+26 pp** |
| Change management | 43% | 23% | +20 pp |
| SQL | 13% | 6% | +7 pp |
| No-code | 8% | 2% | +6 pp |
| Stakeholders | 60% | 56% | +4 pp |
| Process | 11% | 13% | -3 pp |

*pp = percentage points. Gap = AI-role share minus comparison-role share.*

### Skill comparison at a glance

![Share of job postings mentioning each skill](images/skills-gap.png)

## Key findings: roles and hiring patterns

| Measure | AI roles | Comparison roles |
|---|---:|---:|
| Engineering role family | 34% | 8% |
| Transformation, enablement, adoption and strategy | 17% | 11% |
| Director or executive seniority | 15% | 8% |
| Junior seniority | 2% | 2% |
| Consulting employers | 38% | 25% |
| Average stated years of experience | 6.7 | 5.8 |

Experience is available only when a posting states a number of years; fewer than half of postings in either group do so.

## How the comparison works

| Step | Definition |
|---|---|
| AI-role group | 4,261 postings whose job titles contain AI-related wording |
| Comparison group | 6,609 postings whose job titles do not contain that AI wording |
| Other postings | 6,643 postings excluded from this specific two-group comparison |
| Skill mention | A posting is flagged when its text mentions the skill |
| Share | Postings mentioning a skill divided by postings in that group |
| Gap | AI-role share minus comparison-role share, expressed in percentage points |

The data model uses a **Postings** table with one row per job posting and a related **PostingSkills** table with one row per posting and mentioned skill. This allows skill selections to be analysed against the posting attributes.

## How much to trust the results

### Consistent patterns in the sample

- The LLM mention gap is positive in **all 12 countries**, ranging from 52 to 69 percentage points.
- Agents, Python, RAG and evaluations, and Prompting are also more common in AI-role postings in every sampled country.
- The five largest skill gaps remain substantial across consulting, technology and non-technology employers, and in the English-only subset.

### Interpret with care

- **Change management** varies considerably by employer type and country; the overall gap hides that variation.
- **Stakeholders** and **Process** do not show a consistent difference across all segments.
- **Years of experience** is stated in fewer than half of postings.
- The all-postings country comparison is not fully like-for-like: the US, Germany and UK include an additional `broad_ai` sample. Compare countries within the same role group when making skill-share comparisons.

## What this dataset cannot tell us

- Salary levels or compensation trends.
- An individual's probability of getting hired.
- Whether a skill mention is a mandatory job requirement.
- The total size of each country's job market.
- Long-term hiring trends or forecasts; the sample covers roughly seven weeks.

## Built with

- **Power BI Desktop** — report pages and semantic model
- **Power Query** — data preparation
- **DAX** — analytical measures
- **TMDL** — semantic model definition
- **HTML and CSS** — custom KPI card presentation

## Repository contents

```
images/
  overview.png
  skills.png
  roles.png
  countries.png
  skills-gap.png
README.md
AIJobMarketSkills.pbix   # to be uploaded
```

This is the public-facing presentation repository. It contains the report screenshots and project documentation; development files, source definitions and working materials are kept separately.

## Author

**Ahmed Ashraf Mohamed** · [LinkedIn](https://www.linkedin.com/in/ahmed-ashraf-mohamed-410236369)
