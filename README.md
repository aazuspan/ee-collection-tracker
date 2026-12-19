## Earth Engine collection tracker

[![Update](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml) [![Deploy](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml) [![Test](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml)

This repository tracks the the availability of selected Earth Engine collections with daily updates at 23:30 UTC. Explore the latest acquisition on the [interactive map](https://aazuspan.github.io/ee-collection-tracker/).

## Collection summary

The table below shows the most recent acquisition `system:time_start` for each tracked collection, along with the time that assets were last queried and updated, and the age of the newest asset during the last query. All times are in UTC.

| Collection ID                             | Last acquisition    | Last update         | Newest asset |
| ----------------------------------------- | ------------------- | ------------------- | ------------ |
| **LANDSAT/LC08/C02/T1**                   | 2026-12-10 11:16:26 | 2026-12-19 02:27:35 | 8 days       |
| **LANDSAT/LC08/C02/T1_TOA**[^derived]     | 2026-12-10 11:16:26 | 2026-12-19 02:27:35 | 8 days       |
| **LANDSAT/LC08/C02/T1_L2**                | 2026-12-10 09:39:33 | 2026-12-19 02:27:35 | 8 days       |
| **LANDSAT/LC09/C02/T1**                   | 2026-12-18 04:57:44 | 2026-12-19 02:27:35 | 21 hours     |
| **LANDSAT/LC09/C02/T1_TOA**[^derived]     | 2026-12-18 04:57:44 | 2026-12-19 02:27:35 | 21 hours     |
| **LANDSAT/LC09/C02/T1_L2**                | 2026-12-16 23:12:38 | 2026-12-19 02:27:35 | 2 days       |
| **COPERNICUS/S2**                         | 2026-12-19 00:08:09 | 2026-12-19 02:32:05 | 2 hours      |
| **COPERNICUS/S2_HARMONIZED**[^derived]    | 2026-12-19 00:08:09 | 2026-12-19 02:32:05 | 2 hours      |
| **COPERNICUS/S2_SR**                      | 2026-12-19 00:01:25 | 2026-12-19 02:32:05 | 3 hours      |
| **COPERNICUS/S2_SR_HARMONIZED**[^derived] | 2026-12-19 00:01:25 | 2026-12-19 02:32:05 | 3 hours      |
| **NASA/HLS/HLSS30/v002_RAW2**             | 2026-12-16 23:18:49 | 2026-12-19 02:35:26 | 2 days       |
| **NASA/HLS/HLSS30/v002**[^derived]        | 2026-12-16 23:18:49 | 2026-12-19 02:35:26 | 2 days       |
| **NASA/HLS/HLSL30/v002_RAW2**             | 2026-12-16 23:59:13 | 2026-12-19 02:35:26 | 2 days       |
| **NASA/HLS/HLSL30/v002**[^derived]        | 2026-12-16 23:59:13 | 2026-12-19 02:35:26 | 2 days       |

[^derived]: Earth Engine derives this collection by processing another collection on-the-fly. For efficiency, only the source collection is tracked.