## Earth Engine collection tracker

[![Update](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml) [![Deploy](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml) [![Test](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml)

This repository tracks the the availability of selected Earth Engine collections with daily updates at 23:30 UTC. Explore the latest acquisition on the [interactive map](https://aazuspan.github.io/ee-collection-tracker/).

## Collection summary

The table below shows the most recent acquisition `system:time_start` for each tracked collection, along with the time that assets were last queried and updated, and the age of the newest asset during the last query. All times are in UTC.

| Collection ID                             | Last acquisition    | Last update         | Newest asset |
| ----------------------------------------- | ------------------- | ------------------- | ------------ |
| **LANDSAT/LC08/C02/T1**                   | 2026-12-10 11:16:26 | 2026-12-12 12:25:06 | 2 days       |
| **LANDSAT/LC08/C02/T1_TOA**[^derived]     | 2026-12-10 11:16:26 | 2026-12-12 12:25:06 | 2 days       |
| **LANDSAT/LC08/C02/T1_L2**                | 2026-12-03 12:57:04 | 2026-12-12 12:25:06 | 8 days       |
| **LANDSAT/LC09/C02/T1**                   | 2026-12-11 04:51:33 | 2026-12-12 12:25:06 | a day        |
| **LANDSAT/LC09/C02/T1_TOA**[^derived]     | 2026-12-11 04:51:33 | 2026-12-12 12:25:06 | a day        |
| **LANDSAT/LC09/C02/T1_L2**                | 2026-12-09 23:03:39 | 2026-12-12 12:25:06 | 2 days       |
| **COPERNICUS/S2**                         | 2026-12-12 09:06:25 | 2026-12-12 12:29:57 | 3 hours      |
| **COPERNICUS/S2_HARMONIZED**[^derived]    | 2026-12-12 09:06:25 | 2026-12-12 12:29:57 | 3 hours      |
| **COPERNICUS/S2_SR**                      | 2026-12-12 08:18:31 | 2026-12-12 12:29:57 | 4 hours      |
| **COPERNICUS/S2_SR_HARMONIZED**[^derived] | 2026-12-12 08:18:31 | 2026-12-12 12:29:57 | 4 hours      |
| **NASA/HLS/HLSS30/v002_RAW2**             | 2026-12-10 23:52:31 | 2026-12-12 12:34:57 | a day        |
| **NASA/HLS/HLSS30/v002**[^derived]        | 2026-12-10 23:52:31 | 2026-12-12 12:34:57 | a day        |
| **NASA/HLS/HLSL30/v002_RAW2**             | 2026-12-10 23:52:30 | 2026-12-12 12:34:57 | a day        |
| **NASA/HLS/HLSL30/v002**[^derived]        | 2026-12-10 23:52:30 | 2026-12-12 12:34:57 | a day        |

[^derived]: Earth Engine derives this collection by processing another collection on-the-fly. For efficiency, only the source collection is tracked.