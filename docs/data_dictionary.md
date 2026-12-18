# Data dictionary

All data is simulated. Times are in the data's own clock, with no time zone.

## Raw files

### call_detail.csv (one row per call, 391,679 rows)

| Column | Type in raw file | Meaning |
|---|---|---|
| `session_id` | integer | Call identifier, shared with the agent file |
| `call_start` | text | When the call came in |
| `call_end` | text | When the call ended |
| `queue_name` | text | Queue the call entered. Raw values mix casing (6 spellings for 3 queues) |
| `queue_time_sec` | decimal | Seconds the caller waited in the queue. 1,962 blanks. Capped at 900 |
| `disposition` | text | `handled` or `abandoned`. Raw values mix casing (4 spellings for 2 values) |

### agent_connection_detail.csv (one row per handled call, 365,837 rows)

| Column | Type in raw file | Meaning |
|---|---|---|
| `session_id` | integer | Call identifier |
| `agent_id` | decimal | Agent who took the call. 1,098 blanks |
| `connect_time` | text | When the agent connected |
| `ring_time_sec` | integer | Seconds the call rang before the agent answered |
| `talk_time_sec` | integer | Seconds of conversation. 12 rows hold the glitch value 86,400 |
| `hold_time_sec` | integer | Seconds the caller was on hold. 0 is normal |
| `work_time_sec` | integer | Seconds of after-call work |

## Clean files (output of 01_cleaning)

### calls_clean.csv (388,529 rows)

| Column | Type | Meaning |
|---|---|---|
| `session_id` | text | Unique call id |
| `call_start` | datetime | Decides which 30-minute interval the call belongs to |
| `call_end` | datetime | Never earlier than `call_start` |
| `queue_name` | text | `billing`, `tech support` or `sales` |
| `queue_time_sec` | decimal | Wait in seconds, no blanks, capped at 900 |
| `disposition` | text | `handled` or `abandoned` |

### agents_clean.csv (363,232 rows)

| Column | Type | Meaning |
|---|---|---|
| `session_id` | text | Unique, and every value exists in `calls_clean.csv` |
| `agent_id` | text | Agent id, or `Unknown` for 1,096 calls. Filter `Unknown` out for anything per agent |
| `connect_time` | datetime | When the agent connected |
| `ring_time_sec` | integer | Ring time in seconds |
| `talk_time_sec` | decimal | Talk time in seconds. 12 blanks (the 86,400 glitch values) |
| `hold_time_sec` | integer | Hold time in seconds |
| `work_time_sec` | integer | After-call work in seconds |

Derived in the analysis: `tht` (total handle time of one call) = talk + hold + work.

## kpi_intervals.csv (output of 02_kpi_table, 14,700 rows)

One row is one date, one 30-minute slot and one queue: 175 days x 28 slots (08:00 to 21:30) x 3 queues. Slots with no calls are kept with counts of 0.

| Column | Type | Definition |
|---|---|---|
| `interval` | datetime | Start of the 30-minute slot, from `call_start` rounded down |
| `queue_name` | text | `billing`, `tech support` or `sales` |
| `offered` | integer | All calls that started in the slot |
| `handled` | integer | Offered calls with disposition `handled` |
| `abandoned` | integer | Offered calls with disposition `abandoned` |
| `answered_20` | integer | Handled calls with `queue_time_sec` of 20 or less |
| `wait_sum` | decimal | Total queue seconds of handled calls only |
| `service_level` | decimal | `answered_20 / offered`. Blank when `offered` is 0 (23 slots) |
| `abandon_rate` | decimal | `abandoned / offered`. Blank when `offered` is 0 |
| `asa` | decimal | `wait_sum / handled`. Blank when `handled` is 0 (24 slots: the 23 empty ones and sales on 13 May 21:00, where all 7 calls were abandoned) |

Checks: `offered` sums to 388,529, `handled` to 363,962, `abandoned` to 24,567 and `answered_20` to 267,645.

## Files written by 04_charts into charts/

| File | Content |
|---|---|
| `service_level_by_hour.csv` | Service level per hour (chart 1) |
| `slots_meet_vs_miss.csv` | Share of slots meeting and missing 80/20 (chart 2) |
| `abandonment_by_hour.csv` | Abandonment rate per hour (chart 3) |
| `aht_by_queue.csv` | Average talk, hold, work time and AHT per queue (chart 4) |
| `calls_vs_handle_time_share.csv` | Share of handled calls and of handle time per queue (chart 5) |
| `chart1.html` to `chart5.html` | The five charts |

## KPI definitions

| KPI | Formula | Note |
|---|---|---|
| Service level (80/20) | calls answered within 20 s / calls offered | Abandoned calls are misses. Target 80% |
| Abandonment rate | abandoned / offered | |
| ASA | total queue time of handled calls / handled calls | A lower bound because of the 900 s cap |
| AHT | talk + hold + work, averaged over handled calls | Does not include ring time |
| Total handle time | sum of talk + hold + work | A rough workload view, not a staffing number |

When I aggregate over hours, days or queues, I sum numerators and denominators first and then divide.
