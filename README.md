## Earth Engine collection tracker

[![Update](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml) [![Deploy](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml) [![Test](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml)

This repository tracks the the availability of selected Earth Engine collections with daily updates at 23:30 UTC. Explore the latest acquisition on the [interactive map](https://aazuspan.github.io/ee-collection-tracker/).

## Collection summary

The table below shows the most recent acquisition `system:time_start` for each tracked collection, along with the time that assets were last queried and updated, and the age of the newest asset during the last query. All times are in UTC.

| Collection ID                             | Last acquisition    | Last update         | Newest asset |
| ----------------------------------------- | ------------------- | ------------------- | ------------ |
| **LANDSAT/LC08/C02/T1**                   | 2026-12-03 14:43:56 | 2026-12-08 08:27:02 | 4 days       |
| **LANDSAT/LC08/C02/T1_TOA**[^derived]     | 2026-12-03 14:43:56 | 2026-12-08 08:27:02 | 4 days       |
| **LANDSAT/LC08/C02/T1_L2**                | 2026-11-24 21:06:34 | 2026-12-08 08:27:02 | 13 days      |
| **LANDSAT/LC09/C02/T1**                   | 2026-12-07 00:16:25 | 2026-12-08 08:27:02 | a day        |
| **LANDSAT/LC09/C02/T1_TOA**[^derived]     | 2026-12-07 00:16:25 | 2026-12-08 08:27:02 | a day        |
| **LANDSAT/LC09/C02/T1_L2**                | 2026-12-05 23:25:10 | 2026-12-08 08:27:02 | 2 days       |
| **COPERNICUS/S2**                         | 2026-12-08 05:24:46 | 2026-12-08 08:30:39 | 3 hours      |
| **COPERNICUS/S2_HARMONIZED**[^derived]    | 2026-12-08 05:24:46 | 2026-12-08 08:30:39 | 3 hours      |
| **COPERNICUS/S2_SR**                      | 2026-12-08 05:21:17 | 2026-12-08 08:30:39 | 3 hours      |
| **COPERNICUS/S2_SR_HARMONIZED**[^derived] | 2026-12-08 05:21:17 | 2026-12-08 08:30:39 | 3 hours      |
| **NASA/HLS/HLSS30/v002_RAW2**             | 2026-12-06 23:18:59 | 2026-12-08 08:34:53 | a day        |
| **NASA/HLS/HLSS30/v002**[^derived]        | 2026-12-06 23:18:59 | 2026-12-08 08:34:53 | a day        |
| **NASA/HLS/HLSL30/v002_RAW2**             | 2026-12-06 23:12:56 | 2026-12-08 08:34:53 | a day        |
| **NASA/HLS/HLSL30/v002**[^derived]        | 2026-12-06 23:12:56 | 2026-12-08 08:34:53 | a day        |

[^derived]: Earth Engine derives this collection by processing another collection on-the-fly. For efficiency, only the source collection is tracked.