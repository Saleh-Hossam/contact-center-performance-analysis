

https://github.com/user-attachments/assets/7642b9ee-4d49-434c-b840-12bf1c0ff0c5

# Contact center performance analysis (simulated data)

**Only about 69 in every 100 calls were answered within 20 seconds. The goal was 80.** This project is my attempt to find where and when that happens, what goes with callers hanging up, and what makes calls long.

**[Open the live dashboard](https://saleh-hossam.github.io/contact-center-performance-analysis/)** &nbsp;·&nbsp; [What I found](#what-i-found) &nbsp;·&nbsp; [The notebooks](#how-the-project-is-organized)

![The dashboard opening screen: service level at 68.89% against an 80% target, three key findings and the main numbers](screenshots/01-hero-desktop-dark.png)

I analyzed a **simulated** contact center dataset to find where and when the 80/20 service level is missed, what goes with higher abandonment, and what drives handle time. The data imitates raw call-level exports from a system like Cisco UCCX. It is not real, and it contains no real company, customer or agent information.

I am a junior analyst, and this is a practice project. I treated the two raw files as if they were a real export: I audited them, cleaned them, built an interval KPI table, checked it against a clean answer key, and then analyzed it. I did not look at how the data was generated.

## Questions

1. Where and when is the 80/20 service level missed?
2. What goes with higher abandonment?
3. What drives handle time, and what does that mean for workload?

## The data

| File | One row is | Rows (raw) |
|---|---|---|
| `call_detail.csv` | one call | 391,679 |
| `agent_connection_detail.csv` | one handled call | 365,837 |

- 3 queues (billing, tech support, sales), 175 days (5 Jan to 28 Jun 2026), 30-minute intervals from 08:00 to 22:00.
- Both files are messy on purpose. I used a clean version of the call file (`call_detail_clean.csv`) only to check my work, never to analyze. That file is not in this repo.
- Column meanings are in [docs/data_dictionary.md](docs/data_dictionary.md).

## Headline numbers

| Measure | Value |
|---|---|
| Calls offered | 388,529 |
| Handled / abandoned | 363,962 (93.7%) / 24,567 (6.3%) |
| Answered within 20 seconds | 267,645 |
| **Service level (20 s)** | **68.89%**, target is 80% |
| ASA (average speed of answer) | 24.16 s, a lower bound (see limits) |
| AHT (average handle time) | 408.5 s, about 6.8 minutes |

| Queue | Service level | Abandonment | AHT | Share of handled calls | Share of total handle time |
|---|---|---|---|---|---|
| Billing | 68.5% | 6.35% | 308.9 s | 44.2% | 33.4% |
| Sales | 70.0% | 6.55% | 418.6 s | 22.1% | 22.7% |
| Tech support | 68.6% | 6.13% | 532.6 s | 33.6% | 43.9% |

Service level = answered within 20 s / calls offered. Abandoned calls count as misses. Every rate in this project is built by summing numerators and denominators first, never by averaging percentages.

## What I found

**Findings (the data shows them)**

1. Service level is below 80% almost everywhere. It is 66.8% to 70.8% in every hour, 67.7% to 69.9% on every day of the week, and 68.5% to 70.0% in every queue. No single queue, hour or day explains the gap.
2. 42.7% of the 14,677 queue-slots with calls miss 80/20, and 50.2% of those misses are below 50%. The overall average hides how bad the worst slots are. Slots with severe misses and mild misses both average about 32 calls offered, so volume does not explain the severe ones.
3. Abandonment is lowest in the middle of the day (5.7% at 11:00 and 14:00). It is 7.2% at 08:00 and rises after 16:00 to 10.1% at 21:00. It is also higher at the weekend (Sunday 7.5%, Monday 5.9%). There is no clear queue effect.
4. Tech support has the longest AHT: 532.6 s against 308.9 s for billing, about 72% longer. Talk time is about 82% of that gap. Hold time is about 10 s in every queue.
5. Billing has the most calls, but tech support uses the most agent time: 43.9% of total handle time from 33.6% of handled calls.

**Theories (not tested)**

1. Staffing may be thinner in quiet hours (opening, evening, weekend), which could explain the higher abandonment and longer waits. I have no staffing data.
2. Tech support calls may be longer because they are more complex. I have no call-type data.
3. Overall capacity may be too low for the workload. I have no staffing data to compare it with.

**Observations I could not explain**

- Billing on 5 Jan at 08:30: 3 of 40 calls answered within 20 s (7.5%), 8 abandoned, ASA about 196 s. Billing at 08:30 pooled over all days is 71.9%, so this was a single bad slot.
- 1,096 handled calls have no agent ID. They are spread evenly over the six months, so they are not new agents appearing at some date.

![Service level by hour against the 80% target, and the gap to target in percentage points](screenshots/02-service-level.png)

![Handle time by queue, split into talk, hold and after-call work](screenshots/03-handle-time.png)

## What I would do next

These are ideas, not findings.

1. Get staffing by interval and compare it with workload. This is the only way to test theories 1 and 3.
2. Look at the worst slots first, not only the daily average.
3. Check whether sizing teams by workload (calls times handle time) gives a different picture than sizing by call count, since tech support has a bigger share of handle time than of calls.
4. Check repeat contacts before thinking about an AHT target for tech support, because shorter calls could hurt resolution.

## Limits

- The data is simulated. These results describe this dataset, not real contact centers.
- ASA is a lower bound. 1,451 calls (0.37% of offered) have a queue time of exactly 900 s, which looks like a system cap. ASA is 24.16 s with them and 23.72 s without.
- I checked interval placement against the answer key on one slot only (billing, 5 Jan 08:30), not on all 14,700.
- AHT uses 363,220 of 363,962 handled calls (99.8%). 730 handled calls have no agent row and 12 have a glitch talk time that I set to missing.
- I did not run significance tests, so I do not claim that small differences between days or queues are real.
- No staffing data, so no occupancy and no staffing conclusions.
- I did not do a per-agent analysis.
- Hourly and half-hour numbers are different grains. For example, abandonment is 10.1% at the hour 21:00 and up to 10.6% in single half-hour slots. Both are correct.

![The "What is known, what is not" section: findings, observations I could not explain, and untested theories, kept apart](screenshots/07-findings.png)

## The dashboard

The dashboard is a single file, `index.html`. It opens in any browser with no install, and the chart tables are embedded in it. You can [open it live](https://saleh-hossam.github.io/contact-center-performance-analysis/) or download the file and double-click it.

- Service level by hour, and the gap to the 80% target.
- Queue-slots that meet or miss 80/20.
- Service level and abandonment by queue and by hour, and by day of the week.
- Handle time by queue, and share of calls versus share of handle time.
- My findings, theories and limits, kept apart.
- A **Guided tour** button that walks through the main findings step by step.
- Filters for the hour window and the queue, a Data tables tab with CSV export, and a light and dark mode.
- An Effects button that turns the animations off on slower devices.

It has no date filter, because the small tables behind the charts have no date column.

It works on phones too:

<p>
  <img src="screenshots/04-mobile-hero.png" alt="The dashboard opening screen on a phone" width="260">
  &nbsp;&nbsp;
  <img src="screenshots/05-mobile-service-level.png" alt="The service level chart on a phone" width="260">
</p>

The Data tables tab shows the small tables behind every chart, and each one can be exported as a CSV:

![The Data tables tab, with the tables behind each chart and an Export button](screenshots/08-data-tables.png)

There is also a light mode:

![The dashboard opening screen in light mode](screenshots/06-light-theme.png)

## How I built this

I wrote most of the Python in the four notebooks myself: loading and auditing the data, cleaning it, building the KPI table and the analysis. An AI assistant helped with the harder parts, with formatting the notebooks, and with improving the visuals.

I do not write HTML, CSS or JavaScript. The dashboard code was written by an AI assistant. I decided what it should show, gave the instructions, tested it, and went through several versions until I was happy with this one. I checked the numbers on it against my notebooks.

## How the project is organized

| Notebook | Phase | What it does | Output |
|---|---|---|---|
| `01_cleaning.ipynb` | 1, 2 | Load, audit and clean both files | `calls_clean.csv`, `agents_clean.csv` |
| `02_kpi_table.ipynb` | 3, 4 | Build the 30-minute KPI table and check it against the answer key | `kpi_intervals.csv` |
| `03_analysis.ipynb` | 5 | Where and when service level is missed, abandonment, handle time | none |
| `04_charts.ipynb` | 6 | Five charts and small tables for the dashboard | `charts/` |

<!-- Add a screenshot of a notebook here once you have one, for example the KPI check in 02_kpi_table.ipynb:
![The KPI table check in the second notebook](screenshots/09-notebook-kpi-check.png)
-->

```
contact-center-performance-analysis/
  README.md
  requirements.txt
  index.html                      the dashboard
  og-image.png                    the preview image used when the link is shared
  01_cleaning.ipynb
  02_kpi_table.ipynb
  03_analysis.ipynb
  04_charts.ipynb
  call_detail.csv                 raw, simulated
  agent_connection_detail.csv     raw, simulated
  docs/
    data_dictionary.md
    assumptions_and_decisions.md
  charts/                         5 small tables used by the dashboard
  screenshots/                    the images in this README
```

The cleaned files (`calls_clean.csv`, `agents_clean.csv`), `kpi_intervals.csv` and the chart HTML files are not in the repo. The notebooks create them when you run them.

## How to run

1. Download or clone this repo.
2. Install the packages: `pip install -r requirements.txt`.
3. The two raw files are already next to the notebooks.
4. Run the notebooks in order, 01 to 04, each with Restart and Run All.

The answer key check in `02_kpi_table.ipynb` needs `call_detail_clean.csv`, which I kept out of the repo. That one check cannot be rerun from here.

Numbers to check after each notebook:

| After | You should see |
|---|---|
| 01 | `calls_clean.csv` is 388,529 x 6 and `agents_clean.csv` is 363,232 x 7 |
| 02 | `kpi_intervals.csv` has 14,700 rows, offered 388,529, service level 68.89% |
| 03 | The merge keeps 363,232 rows and has 0 missing queue names |
| 04 | The last cell lists 10 files in `charts/` |

## Cleaning in one table

| | Calls | Agents |
|---|---|---|
| Raw rows | 391,679 | 365,837 |
| Exact duplicates dropped | 1,172 | 730 |
| Reversed timestamps dropped | 25 | |
| Blank queue time dropped | 1,953 | |
| Orphan rows dropped | | 1,875 |
| **Clean rows** | **388,529** | **363,232** |

Every decision, the reason for it and what it does to the KPIs is in [docs/assumptions_and_decisions.md](docs/assumptions_and_decisions.md).
