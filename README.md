# Residential EV Charging Station Analysis — SQL

## Project Overview

As electric vehicles (EVs) become more common, demand for home charging access is rising fast. Many modern apartment buildings have responded by retrofitting their parking garages with **shared charging stations** — ports accessible to any resident in the building, as opposed to private ports reserved for a single tenant.

But shared access comes with shared competition. Nothing is more frustrating for a resident than coming home to find every port occupied. This project analyses a dataset of EV charging sessions from apartment building garages to help building managers better understand how their tenants actually use shared charging infrastructure — who's using it, when demand peaks, and which users occupy ports the longest.

The data is stored in a PostgreSQL database in a single table, `charging_sessions`.

## Database Schema

### charging_sessions

| Column | Definition | Data type |
|-|-|-|
| `garage_id` | Identifier for the garage/building | `VARCHAR` |
| `user_id` | Identifier for the individual user | `VARCHAR` |
| `user_type` | Indicating whether the station is `Shared` or `Private` | `VARCHAR` |
| `start_plugin` | The date and time the session started | `DATETIME` |
| `start_plugin_hour` | The hour (in military time) that the session started | `NUMERIC` |
| `end_plugout` | The date and time the session ended | `DATETIME` |
| `end_plugout_hour` | The hour (in military time) that the session ended | `NUMERIC` |
| `duration_hours` | The length of the session, in hours | `NUMERIC` |
| `el_kwh` | Amount of electricity used (in Kilowatt hours) | `NUMERIC` |
| `month_plugin` | The month that the session started | `VARCHAR` |
| `weekdays_plugin` | The day of the week that the session started | `VARCHAR` |

## Queries & Findings

All queries are available in [`queries.sql`](queries.sql). The raw dataset is available in [`charging_sessions.csv`](charging_sessions.csv).

### 1. Unique Users per Garage

How many distinct individuals are using each garage's shared charging stations?

```sql
-- unique_users_per_garage
SELECT garage_id, COUNT(DISTINCT(user_id)) AS num_unique_users 
FROM charging_sessions
WHERE user_type = 'Shared'
GROUP BY garage_id
ORDER BY num_unique_users DESC;
```

| index | garage_id | num_unique_users |
| ----- | --------- | ---------------- |
| 0     | Bl2       | 18               |
| 1     | AsO2      | 17               |
| 2     | UT9       | 16               |
| 3     | AdO3      | 3                |
| 4     | MS1       | 2                |
| 5     | SR2       | 2                |
| 6     | AdA1      | 1                |
| 7     | Ris       | 1                |
|       |           |                  |

**Finding:** Shared station usage is heavily concentrated in just three garages — Bl2, AsO2, and UT9 — which together account for the large majority of unique users. The remaining garages (AdO3, MS1, SR2, AdA1, Ris) see only a handful of users each, with several down to just one or two. This points to a small subset of buildings driving the bulk of shared charging demand, which is worth keeping in mind for any future capacity planning.

### 2. Most Popular Shared Charging Start Times

When during the week are shared charging stations busiest?

```sql
-- most_popular_shared_start_times
SELECT weekdays_plugin, start_plugin_hour, COUNT(user_id) AS num_charging_sessions
FROM charging_sessions
WHERE user_type = 'Shared'
GROUP BY weekdays_plugin, start_plugin_hour
ORDER BY num_charging_sessions DESC
LIMIT 10;
```

| index | weekdays_plugin | start_plugin_hour | num_charging_sessions |
| ----- | --------------- | ----------------- | --------------------- |
| 0     | Sunday          | 17                | 30                    |
| 1     | Friday          | 15                | 28                    |
| 2     | Thursday        | 16                | 26                    |
| 3     | Thursday        | 19                | 26                    |
| 4     | Sunday          | 18                | 25                    |
| 5     | Sunday          | 15                | 25                    |
| 6     | Wednesday       | 19                | 25                    |
| 7     | Monday          | 15                | 24                    |
| 8     | Friday          | 16                | 24                    |
| 9     | Sunday          | 14                | 23                    |


**Finding:** Every single time slot in the top 10 falls in the afternoon or early evening, between roughly 2 PM and 7 PM — there's no early morning or late-night start time anywhere near the top of the list. Sunday at 5 PM stands out as the single busiest slot overall. This suggests residents are predominantly plugging in after returning home from work or weekend activities, which is exactly the window where port competition is likely to be most intense.

### 3. Users with Long Average Charging Durations

Which users tend to occupy shared stations the longest?

```sql
-- long_duration_shared_users
SELECT user_id, AVG(duration_hours) AS avg_charging_duration
FROM charging_sessions
WHERE user_type = 'Shared'
GROUP BY user_id
HAVING AVG(duration_hours) > 10
ORDER BY avg_charging_duration DESC;
```

| index | user_id  | avg_charging_duration |
| ----- | -------- | --------------------- |
| 0     | Share-9  | 16.845833335          |
| 1     | Share-17 | 12.8945555511         |
| 2     | Share-25 | 12.2144747466         |
| 3     | Share-18 | 12.0888071898         |
| 4     | Share-8  | 11.5504308392         |
| 5     | AdO3-1   | 10.3693869729         |


**Finding:** Only a small number of users average over 10 hours per shared charging session, but one user in particular (Share-9) stands well apart from the rest, averaging close to 17 hours — several hours longer than the next-highest user. Combined with the peak-time finding above, this kind of extended, possibly overnight-plus-workday occupancy from a handful of users is a likely contributor to port unavailability during already-busy hours, and could be a useful starting point for a building manager looking to investigate fair-use policies.

## Limitations

This analysis is based solely on the `charging_sessions` log and comes with a few constraints worth flagging:

- The dataset does not include the **number of shared ports available per garage**, so it isn't possible to calculate a true utilization or occupancy rate — only relative usage volume between garages.
- There's no information on **why** a session ran long (e.g. overnight parking vs. an idle/forgotten plug-in vs. a slow charge), so the long-duration findings describe a pattern, not a cause.
- No resident-level context (e.g. number of EVs per household, building size) is available, so garage-to-garage comparisons reflect raw usage counts rather than usage *per capita*.

## Tools Used

- **PostgreSQL** — SQL querying and aggregation

## Files in this Repository

| File | Description |
|---|---|
| `queries.sql` | All three SQL queries with comments |
| `charging_sessions.csv` | Raw `charging_sessions` dataset |
| `README.md` | This file |
