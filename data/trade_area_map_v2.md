# Laundromat Trade-Area Map v2: Greenville metro / Easley / Anderson, SC
Built 2026-12-17 (ET) for Chad Willis as part of the Thursday weekly scan. Processing was local. No one was contacted.

## What changed vs v1 (2026-12-16)
- 1110 Green Ave (L10): label now says the $125k business listing is SALE PENDING (BizBuySell/BizQuest 2522520, search snippets Dec 16-17 2026). The duplicate ad 2558291 still shows $125k. The building is also listed separately (MLS 1551334, $475k), and status sources conflict: GGAR/Allen Tate snippets say Active, exitrealty says Off Market.
- 3217 W Blue Ridge Dr (L04): label adds that the listing text says cash only / no SBA (BizBuySell results-page SNIPPET, unverified).
- Robin's (X07): label says still-for-sale status is unconfirmed as of Dec 17.
- NEW dot N18: a laundromat closing at 3310 Augusta Rd, name NOT FOUND, with an equipment-only sale at $10k (Shoppok, fetched Dec 17). It is UNVERIFIED (single source) and not counted in supply. Hot spots are unchanged.
- Listing-history notes added:
  - L18 Washzone N Franklin: formerly listed at $825k. LoopNet says no longer advertised (VERIFIED).
  - L19 Washzone Legrand: formerly listed at $900k. Status unconfirmed.
  - L20 Washzone E North: formerly listed at $1.6M. LoopNet says no longer advertised (VERIFIED).
- Counts are now 56 laundromats mapped (42 VERIFIED, 14 UNVERIFIED) plus 4 merged duplicates. Supply is still 48 active stores.
- Apartments (227 complexes, 12,964 cited units) and income bubbles: UNCHANGED. No new data this week.
- Files are now trade_area_map_v2.* in RESULTS/. The v1 files are kept.

---
## v1 notes (still valid except as changed above)
# Laundromat Trade-Area Map v1: Greenville metro / Easley / Anderson, SC
Built 2026-12-16 (ET) for Chad Willis. Processing was done locally on the box. No accounts, API keys, or cloud services were added, and no one was contacted.

## Files (RESULTS/)
- trade_area_map_v1.html: interactive Leaflet map. Leaflet is embedded in the file; the basemap tiles come from public OpenStreetMap. Click any marker to see its source. Layers can be toggled.
- trade_area_map_v1.png: static map of the whole trade area at small scale.
- trade_area_map_v1_hotspots.png: zoomed insets (zoom 13) of the 7 hot spots.
- trade_area_map_v1_data.xlsx: four sheets (laundromats, apartments, income_bubbles, hotspots). The same data is in the four trade_area_map_v1_*.csv files.
- Build scripts are in ../work/ (build.py, render.py, export.py). Running them again reproduces these files.

Trade area is the bounding box 34.45-35.00 N, 82.15-82.75 W (Greenville metro incl. Greer/Taylors/Mauldin/Simpsonville/Fountain Inn, Powdersville/Piedmont/Williamston, Easley/Liberty, Anderson). HUD records in Spartanburg County are excluded.

## Layer counts
**Laundromats (red dots): 55 mapped, plus 4 duplicate listings that were merged and not mapped.**
- 42 VERIFIED. Each has 2+ independent sources (directory, official site, Yelp/MapQuest/Yahoo, OSM) or an official business site.
- 13 UNVERIFIED:
  - 6 are active but have only one source: Lavanderia (6300 White Horse Rd), Wilson Wash and Dry (320 White Horse Rd), Washzone E North (3004 E North St), The Laundry Room (633 NE Main St, Simpsonville), R-2 Laundry Easley (6787 Calhoun Memorial Hwy), and Super Clean Laundry Easley (220 E Main St).
  - 6 are possibly closed or unconfirmed: Eastside Coin Laundry (OSM only), Cedar Lane Laundry (old directory only), Express Laundry Anderson (601 Sayre St, from our Oct note only), TLR The Laundry Room (400 SE Main St, Simpsonville, directory only), and 2 unnamed OSM points (Greer east, Simpsonville).
  - 1 is temporarily closed: Super Coin Laundry, 1700 E North St.
- 48 are treated as active and count toward supply in the hot-spot math.
- Tracked stores have a black ring: 3217 W Blue Ridge Dr, 1110 Green Ave, and Robin's at 902 S B St, Easley.
- New this version vs the Nov siting file: 7 Anderson stores, Homeland Park Dexter (Anderson), The Laundry (Williamston), Sunshine (Fountain Inn), Tiger Wash (Liberty), Super Wash (Greer), and Super Clean (Easley).
- Excluded: dry-cleaner-only shops (for example Custom Cleaners & Laundry at 214 NW Main St, Easley); Palmetto Suds (Woodruff, SC, which is in Spartanburg Co.); and the LaundryRank "The Lavalier Plaza" Belton entry, which has no address and is not identifiable as a laundromat.

**Apartment complexes: 227 mapped. Unit counts total 12,964, of which 10,076 are in subsidized complexes.**
- Subsidized/LIHTC/HUD (blue squares): 148 complexes.
  - 141 have a VERIFIED HUD unit count (LIHTC N_UNITS, MF TOTAL_UNIT_COUNT, or PH dwelling units).
  - 6 are affordable complexes that are not on the HUD lists, each with a count from one cited source: Century Plaza 212, Dunean Creek 60, Gateway at the Green 72, The Riley at Overbrook 88, The Sullivan 180, and Fairview Townhomes 14.
  - 1 has no count (NOT FOUND).
- Market-rate (purple circles): 79 complexes.
  - 13 have a count from one cited source, such as a property or broker page or a news story. Examples: Northbrook 376, Lively Victor Park 318, Tribute Verdae 268, Oak Ridge at Pelham 252, The McClaren 246, Lakecrest 225, Farmhouse at Easley 224, and Deca 217.
  - 66 are shown in grey as "units: NOT FOUND". Their locations come from OSM.
- HUD duplicates were merged: records within 0.08 mi of each other, or within 0.25 mi with a shared name. The merged record is noted on the kept row.

**Income bubbles: 14 circles, each 3 miles in radius.** The data is VERIFIED Census data: ACS 2024 5-year, tract level.
| Bubble | Mean HH income | 90% MOE | Tracts |
|---|---|---|---|
| Anderson - Central | $68.1k | ±$6.3k | 10 |
| Piedmont / Williamston | $70.5k | ±$10.4k | 3 |
| Berea / Parker (White Horse Rd N) | $70.7k | ±$5.8k | 17 |
| Anderson - North (Clemson Blvd/Hwy 81 N) | $82.6k | ±$8.3k | 7 |
| Powdersville | $91.1k | ±$10.2k | 4 |
| Gantt / Welcome (White Horse Rd S) | $93.1k | ±$11.1k | 11 |
| Greer | $94.9k | ±$9.0k | 5 |
| Taylors / Wade Hampton | $99.6k | ±$6.6k | 13 |
| Mauldin | $100.0k | ±$7.8k | 6 |
| Easley | $101.3k | ±$32.4k (wide) | 7 |
| Downtown / Central Greenville | $106.9k | ±$8.8k | 31 |
| Simpsonville | $113.2k | ±$8.5k | 7 |
| Pelham Rd (4100 Pelham) | $130.6k | ±$9.6k | 10 |
| Woodruff Rd / Five Forks | $159.0k | ±$13.9k | 6 |

**Method:** mean = sum of B19025_001 (aggregate household income) / sum of B11001_001 (households), over every tract whose 2024 Census Gazetteer internal point lies within 3 miles of the bubble center. The MOE uses the Census ratio formula and is approximate. Census's own API returned "Missing Key" on 2026-12-16, so the same ACS tables were pulled from the Census Reporter API, which serves Census data without a key.

**Caveat:** a mean is pulled up by high-income households. For example, the 2-mile mean around 1110 Green Ave is $127.7k because the circle takes in Augusta Rd and downtown tracts. Read the bubbles as general income level, not as what renters earn. The Nov siting file has tract-level median and renter income if needed (siting-greenville-piedmont/RESULTS/tracts_v1.csv).

## Hot-spot method (simple, repeatable)
1. Lay a grid of points about every 0.5 mi across the trade area.
2. At each point, count apartment units within 1 and 2 mi (only complexes with a cited count) and active laundromats within 1 and 2 mi.
3. Score = units within 2 mi / (1 + laundromats within 2 mi).
4. Keep only points with at least 150 units within 1 mi and at least 3 complexes within 2 mi. Then take the best points that are at least 2.5 mi apart.
5. Income is the mean HH income of tracts within 2 mi.

The final order below is my judgment. It weighs subsidized units and lower income more heavily because those residents are core laundromat users. The raw score is in the hotspots sheet.

| # | Hot spot | Units 1 mi | Units 2 mi (subsidized) | Laundromats 1 / 2 mi | Nearest laundromat | Mean income 2 mi |
|---|---|---|---|---|---|---|
| 1 | Augusta Rd South / Mauldin Rd (Augusta Hills, Wenwood Rd) | 549 | 1,335 (1,143) | 0 / 0 | 2.08 mi (Smart Wash, 514 White Horse Rd) | $118.7k |
| 2 | Anderson west-central (W Franklin / W Mauldin St) | 369 | 1,124 (1,124) | 1 / 1 | 0.55 mi (LaundryPlus Anderson) | $51.2k |
| 3 | Gantt / White Horse Rd South (Shemwood Crossing) | 171 | 671 (671) | 0 / 1 | 1.77 mi (Smart Wash) | $129.9k* |
| 4 | Laurens Rd / Verdae (Ridge Rd) | 401 | 745 (347) | 0 / 0 | 2.03 mi (Washzone Legrand) | $128.1k |
| 5 | Anderson east (Williamston Rd / Fairview Gardens) | 160 | 395 (395) | 0 / 0 | 2.13 mi (The Laundry Club, E River St) | $59.3k |
| 6 | Downtown / North Main St | 371 | 2,347 (1,884) | 0 / 1 | 1.64 mi (Coin Laundry, Poinsett Hwy) | $122.1k |
| 7 | Pelham Rd west (Oak Ridge at Pelham) | 312 | 693 (60) | 0 / 0 | 2.24 mi (LaundryPlus Howell Rd) | $118.2k |
*The circle includes Augusta Rd tracts. The Gantt tracts themselves are much lower income (see tracts_v1.csv).

Reasoning:
1. **Augusta Rd South / Mauldin Rd** is the best gap in Greenville. It has 1,143 subsidized units within 2 mi (Augusta Hills 260, Berkley Pointe 185, Belle Meade 100, plus Laurel Woods 192 market-rate) and no active laundromat within 2 mi. The 3310 Augusta Rd equipment-sale site is about 1.2 mi away, and its 2-mi ring holds 1,203 units with 0 laundromats. Whether that space was a laundromat is unconfirmed.
2. **Anderson west-central** has the most low-income demand: 1,124 subsidized units and a $51k mean. However, LaundryPlus Anderson (4.8 stars, 102 reviews, open until midnight) is 0.55 mi away. This is a fit for an acquisition or a different sub-corridor, not a head-on new build.
3. **Gantt / White Horse Rd South** has 671 subsidized units (Shemwood Crossing 200, Highland Square II 152). The nearest laundromat is Smart Wash, 1.8 mi away.
4. **Laurens Rd / Verdae** has 0 laundromats within 2 mi, but its units are mixed. Tribute Verdae is newer market-rate and likely has in-unit W/D (an assumption, not data).
5. **Anderson east** is small (395 units) but has no laundromat within 2 mi and a $59k mean.
6. **Downtown / North Main** has big numbers, but they are mostly senior (Towers East 269) and luxury (Deca 217), so it is downgraded.
7. **Pelham Rd west** is mostly market-rate (Oak Ridge 252). Only 60 units are subsidized.

## Pelham Rd and Woodruff Rd compared
- **4100 Pelham Rd** has 312 units within 1 mi and 312 within 2 mi, all from Oak Ridge at Pelham (252) and Pelham Village LIHTC (60). There are 0 laundromats within 2 mi (nearest 3.8 mi), and the 2-mi mean income is $116k. It does not show up as a hot spot on its own; the nearest one is #7, 1.6 mi west.
- **1616 Woodruff Rd** has 200 units within 1 mi (Rocky Creek Apts LIHTC, 0.16 mi away) and 332 within 2 mi. There are 0 laundromats within 2 mi (nearest 3.3 mi), but its 2-mi mean income of $157k is the highest of any site checked.
- Both sites have little competition, but cited apartment density is far below hot spots #1 to #3. Several nearby complexes (The Paragon, Walden Creek, Stoneledge Plantation, Parkside at Butler) have no count, so their density is understated.

## Tracked acquisition stores
| Store | Units 1 mi / 2 mi | Laundromats within 2 mi (incl. itself) | Mean income 2 mi |
|---|---|---|---|
| 3217 W Blue Ridge Dr | 154 / 625 | 6 | $61.4k |
| 1110 Green Ave | 123 / 989 | 4 | $127.7k* |
| Robin's, 902 S B St, Easley | 415 / 756 | 4 | $118.8k |
Blue Ridge is in the most crowded cluster (Speed Queen, Westwood, Lavanderia, and The Laundry Club are all within 2 mi).

## Key data gaps and flags
- Market-rate unit counts are thin: 66 of 79 OSM-named complexes are NOT FOUND, and there is no market-rate layer at all for Anderson, Easley, Powdersville, Greer, or Simpsonville beyond a few complexes. Apartment density outside the HUD lists is therefore understated, especially in suburban corridors (Pelham, Woodruff, Five Forks, Anderson Clemson Blvd).
- OpenStreetMap Overpass was down on 2026-12-16 on every public mirror tried. OSM laundry and apartment points come from the 2026-11-21 pull, which stopped at 34.55 N, so OSM was not checked for Anderson. Anderson laundromats come from LaundryRank plus web listings.
- Market-rate and non-HUD affordable unit counts are single sources. Mauldin Heights (130) covers Mauldin Heights and Parkview combined. The Laurel Woods (192) and Lively Victor Park (318) counts come from search excerpts, and the exact page URL was not captured.
- HUD LIHTC rows flagged NONPROG (for example Towers East) may no longer be monitored as LIHTC. The buildings still exist, but their affordability is uncertain.
- No source checked states whether units have in-unit washers and dryers. That is the biggest swing factor for demand.
- Laundromat machine counts are not on this map; see the Nov equipment_counts_v1.csv. Hours and ratings are only partly covered.
- Hot-spot counts use straight-line distance, not drive time.

## Sources
- HUD LIHTC database: https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/LIHTC/FeatureServer/0
- HUD Multifamily Assisted: .../Multifamily_Properties_Assisted/FeatureServer/0
- HUD Public Housing Developments: .../Public_Housing_Developments/FeatureServer/0
  (all queried 2026-12-16)
- Laundromat directory pages: https://www.laundryrank.com/south-carolina/<city> (anderson, easley, greenville, greer, mauldin, taylors, piedmont, simpsonville, fountain-inn, williamston, liberty, travelers-rest; fetched 2026-12-16). LaundryLocations, Yelp, MapQuest, Yahoo Local, and official store sites are cited per row in the data file.
- Earlier work reused: siting-greenville-piedmont/RESULTS/competitors_v1.csv and multifamily_v1.csv (2026-11-21), and anderson-easley-stores.md (2026-10-04).
- Census ACS 2024 5-year B19025, B11001 (tracts in Greenville 045, Anderson 007, Pickens 077) via https://api.censusreporter.org; tract centroids from the 2024 Census Gazetteer.
- Geocoding for 7 addresses: U.S. Census Geocoder.
- Basemap: OpenStreetMap contributors.
