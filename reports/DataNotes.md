# Data Notes

## Study window

2020-01-01 08:00 to 2025-12-31 07:00 UTC.
Rule: latest start and earliest end of the 7 weather stations. Load data is cut to the same window on Day 3.

## Load data (BC Hydro)

Source: https://www.bchydro.com/energy-in-bc/operations/transmission/transmission-system/balancing-authority-load-data/historical-transmission-data.html
Download dates: FILL

BC Hydro definition: gross telemetered load is the real-time total electricity demand (measured in megawatts) across the British Columbia Balancing Authority transmission system, captured via automated telemetry sensors.
Units: MW, per that definition.
Hourly average or instant reading: unknown. Page does not say.
"Control Area Load" (column) = "Gross Telemetered Load" (page name): assumed same, not confirmed.

2025 file: `BalancingAuthorityLoad 2025.xls`, sheet `HourlyControlAreaReport2025`.

| Column | Meaning | Units | Initial type |
| ------ | ------- | ----- | ------------ |
| Date | Calendar date, m/d/Y | none | string |
| HE | Hour Ending, 1 to 24 | hours | object |
| Control Area Load | Load | MW | int64 |

2025 stats: 8,760 rows. Min 5,359. Max 11,359. Mean 7,682.07.

File Notes:
- 2025, 2024, 2023, 2022 has three rows for headers
- 2021, 2020 have only one row for a header
- 2020 Date column has time in it as well, but all 0s
- 2025, 2020 have normal header names, but other years have "Date ?"
- 2020 has a different column name for Control Area Load

Data Notes:
- Every March is missing a HE = 2 on the second Sunday of March for DST (23 Days)
- and first Sunday of November a 2* indicates the extra hour gained (25 Days)

### Time rules (load)
- HE 1 = 00:00 to 01:00 local. Each row stamps the end of the hour.
- Local Pacific time with DST.
- DST days move each year: spring = 2nd Sunday of March (23 rows), fall = 1st Sunday of November (25 rows, HE `2` and `2*`).
- `2*` is the repeated hour, not a duplicate.

| Year | Spring (23 rows) | Fall (25 rows) | Expected rows |
| ---- | ---------------- | -------------- | ------------- |
| 2020 | Mar 8 | Nov 1 | 8,784 |
| 2021 | Mar 14 | Nov 7 | 8,760 |
| 2022 | Mar 13 | Nov 6 | 8,760 |
| 2023 | Mar 12 | Nov 5 | 8,760 |
| 2024 | Mar 10 | Nov 3 | 8,784 |
| 2025 | Mar 9 | Nov 2 | 8,760 |

Years 2020 to 2024: dates from the rule
Loader must find DST days from the data, no hardcoded dates.

## Weather data (ECCC)

Source: https://climate-change.canada.ca/climate-data/#/hourly-climate-data
Download dates: FILL
- 7 stations kept, Prince Rupert dropped. See `STATIONS.md`.
- Raw files untouched in `data/raw/weather/`. Cleaned stack: `data/processed/weather_stacked.csv`.
- Each file row has station name and climate ID.

### Time rules (weather)
- ECCC uses Local Standard Time, no DST. ECCC says: "Add 1 hour to adjust for Daylight Saving Time where and when it is observed."
- `LOCAL_DATE` and `UTC_DATE` both in file. Offset constant per station: 8 hours for six stations, 7 for Cranbrook. No DST leak found.
- Hour start or end: unknown. 

## One clock plan

Use UTC for both datasets.
- Weather: `UTC_DATE`.
- Load: convert Date + HE (local Pacific, DST) to UTC. HE is hour ending, so shift to the weather hour convention on Day 4. Handle `2*` explicitly.
- From 2nd Sunday of March to 1st Sunday of November, load clock is 1 hour ahead of weather LST for stations at offset 8.

## Data quality summary

- Duplicates in weather: 0.
- Missing weather hours per station: 10 (Fort St. John) to 116 (Cranbrook).
- Shared outage 2022-04-22 at 5 stations.
- Blank TEMP under 0.15% at all 7 kept stations.
- Gaps not filled yet.

## Open questions

1. Hour start or hour end in ECCC stamp?
2. Gap fill rule: how many hours to interpolate?
3. Keep 2020 (COVID) in training?
4. Is load an hourly average? Unknown.
5. Fort St. John offset 8 vs expected 7. Not blocking.