# Flood extent and flooded land cover in the Opava valley (Czechia) after Storm Boris, September 2024: a Sentinel-1 SAR study

**Author:** Tamta Chitadze, M1 Environmental Hazards and Risks Management, Université Côte d'Azur
**Course:** GIS Programming, 2026

## Research question
What share of the area flooded around Ostrava in September 2024 was cropland, grassland, forest or built-up, as seen by Sentinel-1?

**Hypothesis:** most of the flooded area detected by Sentinel-1 is on cropland and grassland, because these classes dominate the flat floor of the Opava valley.

## Data
- Sentinel-1 GRD (VV), relative orbit 124, descending, 05:01 UTC: 3 September (before), 15 September (during) and 27 September 2024 (after, visual comparison only)
- ESA WorldCover v200 (2021), JRC Global Surface Water v1.4, Copernicus DEM GLO-30 (2024_1)
- Study area and reference flood maps: Copernicus EMS activation EMSR756, AOI 05 Ostrava

All data are accessed in Google Earth Engine; nothing needs to be downloaded.

## Method (short)
1. 5 × 5 median filter on the VV images (dB values)
2. Forest, built-up areas and slopes ≥ 5° masked before computing the histograms
3. One water threshold per date, at the lowest point of the valley of its own histogram: −14.75 dB (15 Sept) and −18.75 dB (3 Sept)
4. Flood = water on 15 September and not water on 3 September, minus permanent water (JRC) and slopes ≥ 5°, keeping groups of at least 8 pixels
5. Flooded area per land-cover class (ESA WorldCover), sensitivity test (thresholds ± 2 dB) and comparison with Copernicus EMS

## Main results
- 8.50 km² of new water on 15 September 2024 (3.9 % of the 220 km² study area)
- 95 % of the detected flood lies on cropland and grassland, which cover 49 % of the study area; tree cover and built-up land (also 49 % of the area) hold only 1.5 %
- The flooded area ranges from 5.9 to 11.8 km² when the 15 September threshold moves by ± 2 dB
- The detected area is 55 % of the Copernicus EMS maximum extent (15.46 km²); both maps show more than 90 % of the flood on open agricultural land

The limits of the method (water under trees and between buildings, 12-day revisit, threshold dependence, pixel grid) are discussed in Section 4.3 of the notebook.

## Files
- `CHITADZE_Tamta_Project.ipynb`: full report and code, with all outputs saved

## How to run
1. Open the notebook in Google Colab: [Open in Colab](https://colab.research.google.com/github/Tamta816/sentinel1-storm-boris-ostrava/blob/main/CHITADZE_Tamta_Project.ipynb)
2. A Google Earth Engine account and a registered Cloud project are needed. Replace the value of `GEE_PROJECT` in the settings cell with your own project ID.
3. Run all cells (Runtime → Run all). The run takes a few minutes.

Interactive maps (folium) are not displayed on GitHub; all figures used in the report are also saved as still images in the notebook.

## Use of AI
AI tools (Claude; ChatGPT and Gemini for cross-checking) were used for code, explanations and text. The full declaration, including how the output was checked, is at the top of the notebook.
