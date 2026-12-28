# US Real Estate Market Map

An interactive map of every US county for finding cheap places to buy or rent, or places with a good rental yield. Pick what to
look at, pick a data source, set a level (and, where the source has one, a minimum count), optionally add a trend filter, and the
counties that pass are colored.

- **Sales price:** Zillow typical home value (modeled index) or Census ACS median home value. Optional minimum counts: homes
  for sale now (Zillow) or owner-occupied homes valued under your price (ACS).
- **Rent per month:** Zillow typical rent, Census ACS median gross rent (what current tenants pay), or HUD Fair Market
  Rent by bedroom count (what a household moving in now should expect to pay).
- **Cap rate (rent minus property tax only):** 12 x monthly rent / value - property tax rate. Nothing else is subtracted:
  vacancy, management, maintenance and insurance are not included, so real cap rates are lower. The property tax rate is the
  county's Census median real estate tax divided by its median home value. The source decides which numbers are paired:
  Zillow value + Zillow rent, ACS value + ACS rent, or Zillow value + HUD rent for a chosen bedroom count.
- **Trend:** optionally require the 1-year or 5-year % change of the same measure (price, rent or cap rate) to fall between two
  numbers, and optionally color the map by that change. Zillow compares the latest month with 12 and 60 months earlier; HUD compares
  fiscal year 2027 with 2026 and 2022; ACS compares the 2020-2024 release with the 2015-2019 release (5-year only). The cap rate
  change comes only from rent and value moving, because the tax rate is held constant.

## Data and attribution

- Zillow Research public data (home value index, observed rent index, median sale price, for-sale inventory), county level.
  Data provided by Zillow. https://www.zillow.com/research/data/
- U.S. Census Bureau, American Community Survey 2024 and 2019 5-year estimates (tables B25077, B25064, B25075, B25063, B25103,
  B25001, B25003).
- U.S. Department of Housing and Urban Development, Fair Market Rents, fiscal years 2027, 2026 and 2022.
- County outlines: us-atlas 3.0.1 (Census cartographic boundaries). Libraries: d3 7.9.0, topojson-client 3.1.0.

## Limits worth knowing

- Zillow values are modeled and smoothed, not average sale prices. Zillow rent covers only about 1,300 counties.
- ACS rents are what current tenants pay (older leases, subsidized units) and include utilities, so they run below today's asking
  rents but slightly overstate what a landlord keeps. ACS has no 1-year change.
- HUD sets one rent per metro area or county, so neighboring counties often share a value.
- Cap rates need a property tax figure, so counties without one are left out. Cap rates ignore all operating costs other than
  property tax, plus condition and financing.
- Puerto Rico, Connecticut's nine ACS planning regions and two Alaska areas have no outline on this map.

Open `index.html`; everything runs in the browser and needs no server.
