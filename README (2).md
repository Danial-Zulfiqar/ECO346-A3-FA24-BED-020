# ECO346-A3-FA24-BED-020

**ECO346 Data Visualization Techniques for Economists - Assignment 3 (Fall 2026), Section A**
              Name: **Danial Zulfiar**          |Registration number: **FA24-BED-020** | Language: **Python 3 (Jupyter notebook)** | Focus country: **Bahrain (BHR)**

Open `code/a3_solar_maps.ipynb` and run **Kernel > Restart & Run All** . The notebook reads every file directly from
`https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/...` , writes the four SVG maps into `figures/`, and saves every reported number in `results.json`.
Libraries are listed in `requirements.txt`.

## Focus country
N = 020, so k = ((20 - 1) mod 217) + 1 = **20**. The 20th row of `countries.csv` is **BHR - Bahrain**.

---

## Question 1 - Joining data to a world map

| Item | Result |
|---|---|
| 1.1 Countries remaining (2023, non-missing `solar_share_elec`, aggregates removed) | **210** |
| 1.2 Map units with a value, key `ISO_A3` | **167** |
| 1.2 Map units with a value, key `ISO_A3_EH` (best key) | **169** |
| 1.2 Map units with a value, key `ADM0_A3` | **167** |
| 1.3 Map units (excluding Antarctica) with no value | **7**: French Southern and Antarctic Lands, Kosovo, Lesotho, Northern Cyprus, Somaliland, Ukraine, Western Sahara |
| 1.3 Data rows that find no map unit | **41** |
| 1.4 Focus country Bahrain, 2023 solar share | **0.24 %** |
| 1.4 Does Bahrain have a map unit after the join? | **No** |

**1.3 (80 words max):** ISO_A3 holds -99 for Norway and France, so neither matches any data row. ISO_A3_EH carries their real codes and fixes this. The 41 unmatched data rows are mostly tiny islands and city-states, such as Malta, Maldives, Singapore and Bahrain, which are too small to appear as polygons on a 110m map.

**1.4 reason:** Bahrain is too small to appear as its own unit in the 110m world map, so its 0.24% value has nothing to attach to.

### 1.5 Map: solar share of electricity, 2023 (Equal Earth)
![Solar share of electricity 2023, Equal Earth projection](figures/fig1_solar_share_2023_equal_earth.svg)

*Projection: Equal Earth (EPSG:8857), Antarctica omitted, sequential palette, gray = no data. Source: Our World in Data (`owid_energy_solar.csv`).*

---

## Question 2 - Projections change what a map says

### 2.1 Share of total area by continent (all map units except Antarctica, %)

| Continent | Web Mercator (EPSG:3857) | Equal Earth (EPSG:8857) |
|---|---|---|
| Asia | 14.4 | 23.1 |
| Africa | 10.2 | 22.2 |
| North America | 34.6 | 18.1 |
| Europe | 31.1 | 17.1 |
| South America | 6.4 | 13.2 |
| Oceania | 3.3 | 6.3 |
| Seven seas (open ocean) | 0.0 | 0.0 |

(Natural Earth places Russia in Europe. "Seven seas" is the French Southern and Antarctic Lands.)

### 2.2 The Question 1 map in two projections
![Web Mercator versus Equal Earth](figures/fig2_web_mercator_vs_equal_earth.svg)

*Top: Web Mercator (EPSG:3857). Bottom: Equal Earth (EPSG:8857). Same data, same palette, Antarctica omitted, gray = no data.*

**2.3 (100 words max):** Use Equal Earth. People judge a choropleth by how much area each colour covers, and Web Mercator exaggerates area away from the equator. In my table Europe takes 31.1% of mapped land in Mercator but 17.1% in Equal Earth, while Africa drops from 22.2% to 10.2%. That makes Africa look minor and Europe dominant. Equal Earth preserves relative areas, so each colour's visual weight is honest.

---

## Question 3 - Mapping change (2023 minus 2013, percentage points)

| Item | Result |
|---|---|
| Countries on the map with a change | **169** |
| Countries with a fall | **1** (Slovakia, -0.004 pp); 20 unchanged at 0; 148 rose |
| Largest increase | **Palestine, +40.0 pp** (0.0 % in 2013 to 40.0 % in 2023) |
| Focus country (Bahrain) | **+0.24 pp** (0.0 % to 0.24 %) |

**3.2 Palette choice:** sequential.

### Map: change in solar share, 2013 to 2023
![Change in solar share 2013 to 2023](figures/fig3_solar_share_change_2013_2023.svg)

*Projection: Equal Earth (EPSG:8857), Antarctica omitted, sequential palette starting at 0, gray = no data.*

**3.3 (80 words max):** 148 of the 169 countries rose, 20 were unchanged, and only Slovakia fell, by 0.004 points. Because almost every value is zero or above, a sequential palette starting at 0 shows the size of the gains clearly. A diverging palette would give half its colours to negative values that barely exist, and it would pull attention to the zero midpoint instead of the large increases.

---

## Bonus - Dorling cartogram
![Dorling cartogram of solar share, circle area = population](figures/fig4_dorling_cartogram_bonus.svg)

*Circle area = 2023 population (`wdi_multi.csv`), colour = 2023 solar share, gray = no data. Circle positions based on Equal Earth (EPSG:8857), Antarctica omitted.*

**Bonus (80 words max):** Circle area follows population, so India, China, the USA and Pakistan become huge circles with modest shares of about 6%. The highest-share countries, such as Palestine, Namibia and Lebanon, are small circles. The world map lets vast, thinly populated countries like Australia and Russia dominate. The cartogram shows that most people live where solar shares are low to moderate.

---

## Repository contents
- `code/a3_solar_maps.ipynb` - the whole analysis (each section is labelled with its question number)
- `figures/` - the four SVG maps
- `results.json`, `area_shares_by_continent.csv` - numbers produced by the notebook
- `requirements.txt` - Python libraries
