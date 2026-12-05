## Earth Engine collection tracker

[![Update](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/update.yaml) [![Deploy](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/pages.yaml) [![Test](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml/badge.svg)](https://github.com/aazuspan/ee-collection-tracker/actions/workflows/test.yaml)

This repository tracks the the availability of selected Earth Engine collections with daily updates at 23:30 UTC. Explore the latest acquisition on the [interactive map](https://aazuspan.github.io/ee-collection-tracker/).

## Collection summary

The table below shows the most recent acquisition `system:time_start` for each tracked collection, along with the time that assets were last queried and updated, and the age of the newest asset during the last query. All times are in UTC.

| Collection ID                             | Last acquisition    | Last update         | Newest asset |
| ----------------------------------------- | ------------------- | ------------------- | ------------ |
| **LANDSAT/LC08/C02/T1**                   | 2026-12-03 14:43:56 | 2026-12-05 04:37:41 | a day        |
| **LANDSAT/LC08/C02/T1_TOA**[^derived]     | 2026-12-03 14:43:56 | 2026-12-05 04:37:41 | a day        |
| **LANDSAT/LC08/C02/T1_L2**                | 2026-11-24 21:06:34 | 2026-12-05 04:37:41 | 10 days      |
| **LANDSAT/LC09/C02/T1**                   | 2026-12-04 06:16:15 | 2026-12-05 04:37:41 | 22 hours     |
| **LANDSAT/LC09/C02/T1_TOA**[^derived]     | 2026-12-04 06:16:15 | 2026-12-05 04:37:41 | 22 hours     |
| **LANDSAT/LC09/C02/T1_L2**                | 2026-12-02 22:57:26 | 2026-12-05 04:37:41 | 2 days       |
| **COPERNICUS/S2**                         | 2026-12-05 01:47:14 | 2026-12-05 04:42:02 | 3 hours      |
| **COPERNICUS/S2_HARMONIZED**[^derived]    | 2026-12-05 01:47:14 | 2026-12-05 04:42:02 | 3 hours      |
| **COPERNICUS/S2_SR**                      | 2026-12-05 01:05:15 | 2026-12-05 04:42:02 | 4 hours      |
| **COPERNICUS/S2_SR_HARMONIZED**[^derived] | 2026-12-05 01:05:15 | 2026-12-05 04:42:02 | 4 hours      |
| **NASA/HLS/HLSS30/v002_RAW2**             | 2026-12-02 23:38:19 | 2026-12-05 04:46:33 | 2 days       |
| **NASA/HLS/HLSS30/v002**[^derived]        | 2026-12-02 23:38:19 | 2026-12-05 04:46:33 | 2 days       |
| **NASA/HLS/HLSL30/v002_RAW2**             | 2026-12-02 23:52:47 | 2026-12-05 04:46:33 | 2 days       |
| **NASA/HLS/HLSL30/v002**[^derived]        | 2026-12-02 23:52:47 | 2026-12-05 04:46:33 | 2 days       |

[^derived]: Earth Engine derives this collection by processing another collection on-the-fly. For efficiency, only the source collection is tracked.