
# Surface Change Analysis after the August 2026 Bhotekoshi–Trishuli Flash Flood, Nepal

Using Sentinel-2 and the JRC Global Surface Water dataset

Purnika Thapaliya · M1 RISKS · GIS Programming · December 2026

This project studies the recent flash flood and debris flow in Nepal on August 26,2026. It aims to visually and mathematically explore the changes brought by the event in the surface area near the Trishuli-Bhotekoshi river. Simple backscatter results gave distorted results, probably due to steep nature of the area, so Sentinel-2 Level-2A was chosen for mapping. Two study areas were chosen: one in the upstream region, including Bhotekoshi river and downstream region, including Trishuli river. A 400m buffer was drawn on each side of the river inside the area of interest and NDVI of each pixel in them was calculated. NDVI less than 0.2 was categorized as bare land, which includes water, debris, roof, lands,etc. In the upstream region, the bare land rose from 8.7% to 26.5%, whereas in the downstream region 12.3% to 35.2%. The change in surfaces were also verified using a histogram, which showed that the brightness pixels rose from 7.6 % to 33.7 % (with varying cutoff values) along the river basins from August 12 to August 27. It was produced using the mean of reflectance bands ( B2, B3, B4) of both areas of interest before and after the flood. The results displayed a change that coincided with the actual occurrence of the flash flood.

## OBJECTIVES

1. To calculate the surface change near the river basins after the flash flood and compare it to before disaster.
2. To compare the severity of impact of the flood on surface change in the upstream and downstream regions.

## Data

| Item | Value used |
|---|---|
| Sensor, product | Sentinel-2 Level-2A surface reflectance, harmonized collection (COPERNICUS/S2_SR_HARMONIZED), 10 m pixels |
| Bands | B2, B3, B4 (blue, green, red) for brightness and true colour; B4 and B8 (red, near-infrared) for NDVI; SCL for cloud masking |
| Dates | Before: 12 August 2026. After: 27 August 2026. Later: 12 November 2026. NDVI timeline: 14 dates, 3 June to 30 November 2026 |
| Study areas | Upstream Syabrubesi (18 km²) and Downstream Nuwakot (14 km²), analysis boxes buffered by 500 m |
| River strip | 400 m on each side of JRC permanent water (occurrence > 50%) |
| Cloud handling | Pixel by pixel: SCL classes 0, 1, 3, 8, 9, 10 removed (no data, saturated, shadow, medium/high cloud, cirrus). No whole-image cloud limit. Timeline dates dropped if under 30% of the strip is clear |
| Bare-ground rule | NDVI < 0.2 (includes water, debris, roofs). Pre/post NDVI comparison follows Notti et al. (2023) |
| Brightness rule | Mean of B4, B3, B2; threshold by eye: 0.14 (12 Aug), 0.11 (27 Aug) |
| Calculation scale | 30 m for shares and histograms (60 bins from 0 to 0.45) |
| Other data | WWF HydroSHEDS (river line for the map only), Esri World Imagery (map background) |
| Platforms | Google Colab (Python: numpy, scipy, matplotlib, contextily), Google Earth Engine |

## Analysis check

1. **Same threshold check**
   After is bigger every time
2. **Data quality**
   Upstream has 100-95% clarity, downstream has 100-99% clarity
3. **Later date (12 November)**
   To check whether the change in the surface was temporary, results suggested otherwise
4. **Comparison with the true-colour image**
   To manually check if the red and yellow strips lie on the river banks and bare grounds

