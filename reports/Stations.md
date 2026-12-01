# Stations

Source: https://climate-change.canada.ca/climate-data/#/hourly-climate-data
Files: 43 hourly CSVs in `data/raw/weather/` (not in Git). 8 stations, about 420k rows.

## Station list

| Region | Station (as in files) | Climate ID | Lat/Lon | Elevation | Keep? |
| ------ | --------------------- | ---------- | ------- | --------- | ----- |
| Southwest | VANCOUVER INTL A | 1108395 | 49.19°N, 123.18°W | 4.3 m | Keep |
| Southwest | VICTORIA INTL A | 1018621 | 48.65°N, 123.43°W | 19.5 m | Keep |
| Southern Interior | KELOWNA | 1123939 | 49.96°N, 119.38°W | 433.1 m | Keep |
| Southern Interior | KAMLOOPS A | 1163781 | 50.70°N, 120.45°W | 345.3 m | Keep |
| Kootenays | CRANBROOK A | 1152105 | 49.61°N, 115.78°W | 940.0 m | Keep |
| Central Interior | PRINCE GEORGE | 1096439 | 53.88°N, 122.68°W | 691.0 m | Keep |
| Northeast | FORT ST. JOHN A | 1183001 | 56.24°N, 120.74°W | 694.9 m | Keep |
| North Coast | PRINCE RUPERT | 1066482 | 54.29°N, 130.44°W | 35.4 m | DROP |

## Coverage (from the downloaded files, 2020-01-01 to 2025-12-31 local)

| Station | Rows | Missing hours | Gaps | Longest gap (h) | Longest gap start (UTC) | UTC offset (h) |
| ------- | ---- | ------------- | ---- | --------------- | ----------------------- | -------------- |
| VANCOUVER INTL A | 52,520 | 65 | 54 | 9 | 2022-04-22 16:00 | 8 |
| VICTORIA INTL A | 52,526 | 59 | 42 | 12 | 2022-04-22 08:00 | 8 |
| KELOWNA | 52,499 | 86 | 19 | 24 | 2022-04-22 01:00 | 8 |
| KAMLOOPS A | 52,554 | 31 | 18 | 14 | 2022-04-22 11:00 | 8 |
| CRANBROOK A | 52,469 | 116 | 87 | 10 | 2024-06-11 03:00 | 7 |
| PRINCE GEORGE | 52,506 | 79 | 24 | 16 | 2022-04-22 09:00 | 8 |
| FORT ST. JOHN A | 52,575 | 10 | 9 | 2 | 2022-10-05 09:00 | 8 |
| PRINCE RUPERT | 52,504 | 81 | 23 | 23 | 2020-01-23 23:00 | 8 |

## Blank values (percent of rows)

| Station | TEMP | RELATIVE_HUMIDITY | WIND_SPEED |
| ------- | ---- | ----------------- | ---------- |
| VANCOUVER INTL A | 0.00 | 0.01 | 0.01 |
| VICTORIA INTL A | 0.01 | 0.01 | 0.00 |
| KELOWNA | 0.02 | 0.40 | 0.04 |
| KAMLOOPS A | 0.01 | 0.01 | 0.01 |
| CRANBROOK A | 0.01 | 0.01 | 0.01 |
| PRINCE GEORGE | 0.14 | 0.14 | 0.18 |
| FORT ST. JOHN A | 0.10 | 0.11 | 0.00 |
| PRINCE RUPERT | 1.77 | 2.61 | 0.04 |

## Temperature range (sanity check, °C)

| Station | Min | Max | Mean |
| ------- | --- | --- | ---- |
| VANCOUVER INTL A | -14.5 | 32.1 | 10.7 |
| VICTORIA INTL A | -10.6 | 38.7 | 10.4 |
| KELOWNA | -31.6 | 43.8 | 9.2 |
| KAMLOOPS A | -29.4 | 46.4 | 9.9 |
| CRANBROOK A | -36.1 | 39.6 | 6.9 |
| PRINCE GEORGE | -43.4 | 37.7 | 4.6 |
| FORT ST. JOHN A | -40.0 | 37.8 | 3.0 |
| PRINCE RUPERT | -16.5 | 28.9 | 7.8 |

## Notes

- **Study period:** 2020-01-01 to 2025-12-30 (UTC). Every station is about 23 hours short at the end, so the last day is cut.
- **Duplicates:** 0 (station + UTC time).
- **Missing rows are not blank values.** Rows missing from the file are counted under "Missing hours". Blank cells are counted under "Blank values". Not filled yet.
- **2022-04-22:** the longest gap for Kamloops, Kelowna, Prince George, Vancouver and Victoria all start this day. Looks like one ECCC outage. Kelowna lost 24 hours. 
- **Prince Rupert:** worst station. 1.77% blank temp. 
- **Cranbrook:** many gaps (87) but all short.
- **Columns kept:** STATION_NAME, CLIMATE_IDENTIFIER, LOCAL_DATE, LOCAL_YEAR, LOCAL_MONTH, LOCAL_DAY, LOCAL_HOUR, UTC_DATE, TEMP, RELATIVE_HUMIDITY, WIND_SPEED.
- **Columns dropped:** TEMP_FLAG and PRECIP_AMOUNT (empty in the files checked: confirm all 43 files, FILL), dew point, humidex, windchill, pressure, visibility, weather description, wind direction, ID columns, lat/lon (stored here once).
- **Drop Prince Rupert:** has many missing temperature and humidity values in multiple years (2020, 2021, and 2024). Too many long gaps to fill, would be inventing data if interpolating. Now only 7 stations, and about 367k rows.