## Earth Engine collection tracker

[![Update](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml) [![Deploy](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml) [![Test](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml)

This repository tracks the the availability of selected Earth Engine collections with daily updates at 23:30 UTC. Explore the latest acquisition on the [interactive map](https://aazuspan.github.io/ee-collection-tracker/).

## Collection summary

The table below shows the most recent acquisition `system:time_start` for each tracked collection, along with the time that assets were last queried and updated, and the age of the newest asset during the last query. All times are in UTC.

| Collection ID                             | Last acquisition    | Last update         | Newest asset |
| ----------------------------------------- | ------------------- | ------------------- | ------------ |
| **LANDSAT/LC08/C02/T1**                   | 2026-12-03 14:43:56 | 2026-12-09 07:49:16 | 5 days       |
| **LANDSAT/LC08/C02/T1_TOA**[^derived]     | 2026-12-03 14:43:56 | 2026-12-09 07:49:16 | 5 days       |
| **LANDSAT/LC08/C02/T1_L2**                | 2026-11-27 23:25:30 | 2026-12-09 07:49:16 | 11 days      |
| **LANDSAT/LC09/C02/T1**                   | 2026-12-07 21:37:08 | 2026-12-09 07:49:16 | a day        |
| **LANDSAT/LC09/C02/T1_TOA**[^derived]     | 2026-12-07 21:37:08 | 2026-12-09 07:49:16 | a day        |
| **LANDSAT/LC09/C02/T1_L2**                | 2026-12-06 22:33:08 | 2026-12-09 07:49:16 | 2 days       |
| **COPERNICUS/S2**                         | 2026-12-09 03:18:07 | 2026-12-09 07:52:20 | 5 hours      |
| **COPERNICUS/S2_HARMONIZED**[^derived]    | 2026-12-09 03:18:07 | 2026-12-09 07:52:20 | 5 hours      |
| **COPERNICUS/S2_SR**                      | 2026-12-09 03:14:36 | 2026-12-09 07:52:20 | 5 hours      |
| **COPERNICUS/S2_SR_HARMONIZED**[^derived] | 2026-12-09 03:14:36 | 2026-12-09 07:52:20 | 5 hours      |
| **NASA/HLS/HLSS30/v002_RAW2**             | 2026-12-06 23:51:31 | 2026-12-09 07:55:45 | 2 days       |
| **NASA/HLS/HLSS30/v002**[^derived]        | 2026-12-06 23:51:31 | 2026-12-09 07:55:45 | 2 days       |
| **NASA/HLS/HLSL30/v002_RAW2**             | 2026-12-06 23:18:31 | 2026-12-09 07:55:45 | 2 days       |
| **NASA/HLS/HLSL30/v002**[^derived]        | 2026-12-06 23:18:31 | 2026-12-09 07:55:45 | 2 days       |

[^derived]: Earth Engine derives this collection by processing another collection on-the-fly. For efficiency, only the source collection is tracked.