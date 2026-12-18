# Assumptions and decisions

All data is simulated. This file lists every choice I made that changes a number, why I made it, and what it does to the KPIs. The notebooks hold the evidence.

## 1. KPI conventions I used

| Choice | What I used | Another way, and what it would change |
|---|---|---|
| Service level denominator | Calls offered, so abandoned calls are misses | Handled calls only would give about 73.5%, but it hides the abandoned calls |
| Answered "within 20 s" | Handled and queue time of 20 s or less (exactly 20 counts) | A strict "under 20 s" would lower it slightly |
| Which slot a call belongs to | The slot of `call_start` | Using `call_end` would move long calls into later slots |
| ASA | Handled calls only | Including abandoned calls would mix two different waits |
| AHT | Talk + hold + work | Some centers add ring time. I did not |
| Empty slots | Kept with 0 calls. Rates are blank, not 0 | Filling 0 would say service was perfect or terrible when nobody called |
| Short abandons | I counted every abandoned call | Some centers leave out very short abandons. I did not, and I did not check any official standard |

The last row is general industry practice as far as I know. It is not something I verified against a standard.

## 2. Cleaning decisions (notebook 01)

| # | Issue | What I found | Decision | Effect on the KPIs |
|---|---|---|---|---|
| 1 | Types | `session_id` is a number, times are text | IDs become text, times become datetimes | None |
| 2 | Labels | 6 queue spellings and 4 dispositions, only casing differed | Strip spaces and lowercase. Result: 3 queues, 2 dispositions. Totals still add up (billing 172,715 + 538 = 173,253) | Without it, queues would be split in half |
| 3 | Duplicates | Calls: 1,172 full-row duplicates, equal to the `session_id` duplicates. Agents: 730, same check | Drop them. They are exact copies | Prevents double counting |
| 4 | Blank `agent_id` | 1,098 rows (1,096 after duplicates). Spread over every month (159 to 223 each), so not new agents | Keep as `Unknown` | None on service level, ASA or AHT. Must be filtered out for per-agent work |
| 5 | Talk time of 86,400 | 12 rows. The next largest value is 2,754, so this is a cliff, not a long tail | Set to missing and keep the call | Out of AHT only. Still counted as handled |
| 6 | `call_end` before `call_start` | 25 calls, all exactly 30 s reversed | Drop them. `call_start` decides the interval, and if one time is wrong I cannot trust the other | 0.006% of calls. Setting `call_end` to missing and keeping them would also have been fine |
| 7 | Blank `queue_time_sec` | 1,953 calls after steps 3 and 6. Blank rate is 0.49% to 0.51% in every queue. 94.9% of them are handled, against 93.7% overall. A blank is not "no wait", because the minimum recorded wait is 1 s and about 100 of them are abandoned | Drop them | Service level is 68.89% against 68.89% in the answer key. Filling with 0 would inflate service level. Filling with the mean or median would invent data. I could not prove the blanks are random |
| 8 | Queue time of exactly 900 s | 1,451 calls (1,268 abandoned, 183 handled). A spike on one value, so it looks like a system cap | Keep all of them | They are misses for service level, so dropping them would inflate it. ASA is 24.16 s with them and 23.72 s without, so I report it as a lower bound |
| 9 | Table roles | | `calls` is the master table for offered, handled, abandoned, service level and ASA. `agents` is only for AHT and per-agent numbers | Keeps the main KPIs from depending on the agent table |
| 10 | Operating window | Calls start only in hours 8 to 21 | Nothing to remove. Counts by hour add up to 388,529 | None |

## 3. Linking the two tables

| Issue | What I found | Decision |
|---|---|---|
| Agent rows with no call | 1,875. All of their ids exist in the raw call file, so they belong to calls I removed in steps 6 and 7 | Drop them. They have no queue, so no KPI can use them |
| Handled calls with no agent row | 730 | Keep. They count everywhere except AHT. Dropping them would remove real handled calls and slightly distort the main KPIs |
| Reconciliation | 1,875 - 730 = 1,145, which is the row gap between `agents` (365,107) and handled calls (363,962) | Checked in both directions |
| Adding `queue_name` to agent rows | Left join from agents to calls on `session_id` | Rows before and after the join are both 363,232, and there are 0 missing queue names |

## 4. Checks against the answer key (notebook 02)

| Check | Result |
|---|---|
| Call count | Key has 1,978 more calls than my table. That is exactly my drops (25 + 1,953) |
| Handled and abandoned | Key has 1,877 more handled and 101 more abandoned. Together 1,978 |
| Service level | 68.89% in both |
| ASA | 24.17 s in the key, 24.16 s in mine |
| Slot placement | One slot checked (billing, 5 Jan 08:30): 40 calls in both |

The slot check covers one slot out of 14,700. The totals match, but I did not prove that every call sits in the right slot.

## 5. Assumptions I did not verify

- The blank queue times and the 25 reversed timestamps are random. I checked them by queue and disposition only.
- The 900 s value is a system cap. It looks like one, but I have no documentation for it.
- Differences between days of the week, hours and queues are small, and I treated them as no meaningful difference without a significance test.
- Any explanation that involves staffing or call complexity is a theory. I have no staffing or call-type data.
