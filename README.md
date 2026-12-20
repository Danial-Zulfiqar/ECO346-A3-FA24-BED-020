# ECO346-A3-FA24-BED-020

**ECO346 Data Visualization Techniques for Economists - Assignment 3 (Fall 2026), Section A**
Name: **Danial Zulfiqar** |  Registration number: **FA24-BED-020** | Language: **Python 3** | Focus country: **Bahrain (BHR)**


## Focus country
N = 020, so k = ((20 - 1) mod 217) + 1 = **20**. The 20th row of `countries.csv` is **BHR - Bahrain**.

## Question 1 - Joining data to a world map
| Item | Result |
|---|---|
| 1.1 Countries left (2023, non-missing `solar_share_elec`, aggregates removed) | **210** |
| 1.2 Map units with a value: `ISO_A3` | **167** |
| 1.2 Map units with a value: `ISO_A3_EH` (best key) | **169** |
| 1.2 Map units with a value: `ADM0_A3` | **167** |
| 1.3 Map units (excl. Antarctica) with no value | **7**: French Southern and Antarctic Lands, Kosovo, Lesotho, Northern Cyprus, Somaliland, Ukraine, Western Sahara |
| 1.3 Data rows with no map unit | **41** |
| 1.4 Focus country Bahrain, 2023 value | **0.24 %** (0.24 % of electricity from solar) |
| 1.4 Bahrain has a map unit after the join? | **No** |

**1.3 explanation (80 words max).** ISO_A3 holds -99 for Norway and France, so neither matches any data row. ISO_A3_EH carries their real codes and fixes this. The 41 unmatched data rows are mostly tiny islands and city-states, such as Malta, Maldives, Singapore and Bahrain, which are too small to appear as polygons on a 110m map.

**1.4 reason.** Bahrain is a small island country that is not drawn as a separate unit in the 110m Natural Earth map, so there is nothing to join its value to.

**1.5 Map:** `figures/fig1_solar_share_2023_equal_earth.svg` (Equal Earth, Antarctica omitted, sequential palette, gray = no data).

## Question 2 - Projections
Share of total area, all map units except Antarctica (%):

| Continent | Web Mercator (EPSG:3857) | Equal Earth (EPSG:8857) |
|---|---|---|
| Asia | 14.4 | 23.1 |
| Africa | 10.2 | 22.2 |
| North America | 34.6 | 18.1 |
| Europe | 31.1 | 17.1 |
| South America | 6.4 | 13.2 |
| Oceania | 3.3 | 6.3 |
| Seven seas (open ocean) | 0.0 | 0.0 |

(Natural Earth puts Russia in Europe. The "Seven seas" unit is the French Southern and Antarctic Lands.)

**2.2 Maps:** `figures/fig2_web_mercator_vs_equal_earth.svg` (Web Mercator and Equal Earth, one above the other).

**2.3 (100 words max).** Use Equal Earth. People judge a choropleth by how much area each colour covers, and Web Mercator exaggerates area away from the equator. In my table Europe takes 31.1% of mapped land in Mercator but 17.1% in Equal Earth, while Africa drops from 22.2% to 10.2%. That makes Africa look minor and Europe dominant. Equal Earth preserves relative areas, so each colour's visual weight is honest.

## Question 3 - Mapping change (2023 minus 2013, percentage points)
| Item | Result |
|---|---|
| Countries on the map with a change | **169** (210 data rows have both years; 41 have no map unit) |
| Countries with a fall | **1** (Slovakia, -0.004 pp); 20 are unchanged at 0; 148 rose |
| Largest increase | **Palestine, +40.0 pp** (0.0 % in 2013 to 40.0 % in 2023) |
| Focus country (Bahrain) | **+0.24 pp** (0.0 % to 0.24 %; computable from the data, although Bahrain is not on the map) |

**3.2 Choice:** sequential palette. **Map:** `figures/fig3_solar_share_change_2013_2023.svg`.

**3.3 (80 words max).** 148 of the 169 countries rose, 20 were unchanged, and only Slovakia fell, by 0.004 points. Because almost every value is zero or above, a sequential palette starting at 0 shows the size of the gains clearly. A diverging palette would give half its colours to negative values that barely exist, and it would pull attention to the zero midpoint instead of the large increases.

## Bonus - Dorling cartogram
`figures/fig4_dorling_cartogram_bonus.svg` (circle area = 2023 population from `wdi_multi.csv`, colour = 2023 solar share; 169 circles, my own Python implementation of Dorling's circle-repulsion algorithm because `cartogram_dorling()` exists only in R).

**What it shows (80 words max).** Circle area follows population, so India, China, the USA and Pakistan become huge circles with modest shares of about 6%. The highest-share countries, such as Palestine, Namibia and Lebanon, are small circles. The world map lets vast, thinly populated countries like Australia and Russia dominate. The cartogram shows that most people live where solar shares are low to moderate.

## Files
- `code/a3_solar_maps.ipynb` - the whole analysis as a Jupyter notebook (every cell is labelled with its question number)
- `figures/` - four SVG maps
- `results.json`, `area_shares_by_continent.csv` - numbers produced by the notebook
