# US Real Estate Market Map

An interactive map of every US county for finding cheap places to buy or rent. Pick sales or rent, pick a data source,
set a maximum price (and, where the source has one, a minimum count), and the counties that pass the filter are colored.

- **Sales:** Zillow typical home value (modeled index) or Census ACS median home value. Optional minimum counts: homes
  for sale now (Zillow) or owner-occupied homes valued under your price (ACS).
- **Rent per month:** Zillow typical rent, Census ACS median gross rent (what current tenants pay), or HUD Fair Market
  Rent by bedroom count (what a household moving in now should expect to pay).

## Data and attribution

- Zillow Research public data (home value index, observed rent index, median sale price, for-sale inventory), county level.
  Data provided by Zillow. https://www.zillow.com/research/data/
- U.S. Census Bureau, American Community Survey 2024 5-year estimates (tables B25077, B25064, B25075, B25063, B25001, B25003).
- U.S. Department of Housing and Urban Development, Fair Market Rents, fiscal year 2027.
- County outlines: us-atlas 3.0.1 (Census cartographic boundaries). Libraries: d3 7.9.0, topojson-client 3.1.0.

## Limits worth knowing

- Zillow values are modeled and smoothed, not average sale prices. Zillow rent covers only about 1,300 counties.
- ACS rents are what current tenants pay (older leases, subsidized units), so they run below today's asking rents.
- HUD sets one rent per metro area or county, so neighboring counties often share a value.
- Puerto Rico, Connecticut's nine ACS planning regions and two Alaska areas have no outline on this map.

Open `index.html`; everything runs in the browser and needs no server.
