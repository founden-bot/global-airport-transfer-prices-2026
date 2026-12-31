> **New (31 Dec 2026):** [NYE 2026–27 & January 2027 Global Airport Transfer Benchmark (119 Airports)](NYE-2026-JANUARY-2027-AIRPORT-TRANSFERS.md) · [Live Web Guide](https://founden-bot.github.io/global-airport-transfer-prices-2026/) · [Compare Live Fares on Roboride.cc](https://roboride.cc)

# Global Robotaxi Service Areas, Airport Curbside Pickup Rules & Airport Transfer Prices (December 2026)

> **New for Jan–Mar 2027:** See **[2027 US Robotaxi Service-Area Maps & 6-Hub City Trip Guide](./2027-US-ROBOTAXI-CITY-MAPS.md)** (San Francisco, Phoenix, Los Angeles, Austin, Miami, and Las Vegas / CES 2027 visual Waymo, Tesla & Zoox zone maps, airport curb rules, and live [2027 itineraries](https://roboride.cc/itineraries)).

**Live interactive map & comparison engine:** [https://roboride.cc](https://roboride.cc)  
**Live auto-updating open dataset:** [https://roboride.cc/data](https://roboride.cc/data)  
**Live read-only MCP Server (AI Assistants):** `https://roboride.cc/api/mcp` ([Discovery Card](https://roboride.cc/.well-known/mcp.json) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=roboride))  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Last Verified Update:** December 24, 2026

## December 26, 2026 — Q1 2027 US Conventions, Live Transfer Calculator & 7-Language CES 2027 Corridors

- **2027 US Conventions Arrival Hub (13 Q1 Events):** [roboride.cc/conventions](https://roboride.cc/conventions) (CES 2027 Las Vegas, JPM Healthcare, SHOT Show, World of Concrete, Barrett-Jackson, WM Phoenix Open, Super Bowl LXI, GDC, SXSW, RSAC, Miami Boat Show & Ultra)
- **Interactive Transfer vs. Rideshare & Robotaxi Calculator:** [roboride.cc/airport-transfer-calculator](https://roboride.cc/airport-transfer-calculator)
- **Permanent Open-Data Archives (CC BY 4.0):** **Zenodo DOI:** [10.5281/zenodo.25645923](https://doi.org/10.5281/zenodo.25645923)
- **2027 CC BY 4.0 Files in this Repo:** [`data/us-airport-robotaxi-2027.csv`](data/us-airport-robotaxi-2027.csv), [`data/us-airport-robotaxi-2027.json`](data/us-airport-robotaxi-2027.json), [`data/conventions-2027-transfers.csv`](data/conventions-2027-transfers.csv), [`data/conventions-2027-transfers.json`](data/conventions-2027-transfers.json), and [`CES-2027-MULTILINGUAL-CORRIDORS.md`](CES-2027-MULTILINGUAL-CORRIDORS.md) (EN, DE, FR, ES, JA, KO, ZH)
- **Korean Hub Launched:** [roboride.cc/ko](https://roboride.cc/ko) · [CES 2027 KO](https://roboride.cc/ko/ces-2027-las-vegas-gonghang-lvcc-taxi-shuttle-uber)


## December 24, 2026 Coverage Expansion

- **63 global cities & 73 airports:** Live robotaxi zone maps and terminal pickup rules at [roboride.cc/cities](https://roboride.cc/cities) and [roboride.cc/airports](https://roboride.cc/airports).
- **50 airport lounge day-pass hubs:** Pay-per-visit lounge coverage (no membership required) at [roboride.cc/lounges](https://roboride.cc/lounges).
- **Waymo capacity & airport luggage benchmarks:** CPUC trip-size distributions and trunk rules in [How Many People Fit in a Waymo](https://roboride.cc/blog/how-many-people-fit-in-a-waymo) and [Waymo Luggage Capacity](https://roboride.cc/blog/waymo-airport-luggage-capacity-ski-golf-bags-holiday-2026).
- **Winter 2026-27 ski transfers & deals:** 127+ Alpine, Canadian, and US ski airport routes at [roboride.cc/ski-transfers](https://roboride.cc/ski-transfers) and verified reader codes at [roboride.cc/deals](https://roboride.cc/deals).
- **Partner & open data hub:** [roboride.cc/partners](https://roboride.cc/partners) · [roboride.cc/data](https://roboride.cc/data)

## Dataset Summary

This open dataset compiled by **[Roboride.cc](https://roboride.cc)** tracks verified commercial autonomous ride-hailing (robotaxi) operations and airport ground-transport transfer prices across **63 global cities** and **73 airports** (22 live commercial robotaxi markets) and **55 major airports** (8 with active autonomous airport pickup; 31 with sourced pre-booked private airport transfer sedan fares), alongside **77 detailed airport & city ground-transport guides**.

Every row is verified directly against primary operator help pages (Waymo, Tesla Robotaxi, Zoox, Apollo Go, WeRide, Verne, May Mobility), official airport authority pickup pages, municipal taxi fare cards, and published partner transfer tariffs.

## Included Files

1. `robotaxi-cities-2026.csv`  -  45 cities with active operators, driverless vs. supervised modes, Waymo invite-code status, freeway eligibility, airport codes, verification dates, and canonical city comparison URLs.
2. `robotaxi-airports-transfers-2026.csv`  -  55 major airports worldwide with robotaxi curb status (`curbside-live`, `sky-train-or-offsite`, `testing`, `not-available`), exact terminal/curb/AirTrain pickup locations, sourced pre-booked sedan transfer prices, and canonical airport page URLs.
3. `robotaxi-coverage-2026.json`  -  Complete structured JSON mirror of the live Roboride.cc open-data API.
4. `airport-transfer-guides-2026.csv`  -  Index of 77 verified 2026 airport-to-downtown, cruise-port, theme-park, and robotaxi traveler guides on Roboride.cc.
5. `datapackage.json` & `CITATION.cff`  -  Frictionless Data Package schema and citation metadata.

## Airports with Active Autonomous Pickup (December 2026)

| Airport | City | Status | Operators | Pre-Booked Sedan Transfer Benchmark |
|---|---|---|---|---|
| [PHX](https://roboride.cc/airports/phx) | Phoenix | curbside-live | waymo | See airport guide |
| [LAS](https://roboride.cc/airports/las) | Las Vegas | curbside-live | zoox;waymo | USD 33 to the Strip |
| [SJC](https://roboride.cc/airports/sjc) | San Francisco Bay Area | curbside-live | waymo | USD 71 to downtown |
| [SFO](https://roboride.cc/airports/sfo) | San Francisco Bay Area | sky-train-or-offsite | waymo | USD 64 to the city center |
| [BNA](https://roboride.cc/airports/bna) | Nashville | curbside-live | waymo | USD 110 to the city center |
| [SAT](https://roboride.cc/airports/sat) | San Antonio | curbside-live | waymo | USD 95 to the city center |
| [DXB](https://roboride.cc/airports/dxb) | Dubai | sky-train-or-offsite | apollo-go;weride | EUR 25 to the city center |
| [WUH](https://roboride.cc/airports/wuh) | Wuhan | curbside-live | apollo-go | EUR 29 to the city center |

## Major Holiday Airports: Robotaxi Status & Sourced Transfer Benchmarks (Sample)

| Airport | Airport Name | City | Robotaxi Status | Sourced Sedan Transfer (Welcome Pickups) |
|---|---|---|---|---|
| [LAX](https://roboride.cc/airports/lax) | Los Angeles International Airport | Los Angeles | not-available | USD 75 (the city center) |
| [SAN](https://roboride.cc/airports/san) | San Diego International Airport | San Diego | not-available | USD 72 (the city center) |
| [AUS](https://roboride.cc/airports/aus) | Austin-Bergstrom International Airport | Austin | not-available | USD 98 (the city center) |
| [ATL](https://roboride.cc/airports/atl) | Hartsfield-Jackson Atlanta International Airport | Atlanta | not-available | USD 67 (downtown) |
| [MIA](https://roboride.cc/airports/mia) | Miami International Airport | Miami | testing | USD 103 (the city center) |
| [IAH](https://roboride.cc/airports/iah) | George Bush Intercontinental Airport | Houston | not-available | USD 94 (the city center) |
| [DFW](https://roboride.cc/airports/dfw) | Dallas/Fort Worth International Airport | Dallas | not-available | USD 60 (the city center) |
| [MCO](https://roboride.cc/airports/mco) | Orlando International Airport | Orlando | not-available | USD 65 (the city center) |
| [DEN](https://roboride.cc/airports/den) | Denver International Airport | Denver | not-available | USD 88 (the city center) |
| [ORD](https://roboride.cc/airports/ord) | Chicago O'Hare International Airport | Chicago | not-available | USD 90 (the city center) |
| [BOS](https://roboride.cc/airports/bos) | Boston Logan International Airport | Boston | not-available | USD 94 (the city center) |
| [SEA](https://roboride.cc/airports/sea) | Seattle-Tacoma International Airport | Seattle | not-available | USD 75 (the city center) |
| [DCA](https://roboride.cc/airports/dca) | Ronald Reagan Washington National Airport | Washington, D.C. | not-available | USD 72 (downtown) |
| [IAD](https://roboride.cc/airports/iad) | Washington Dulles International Airport | Washington, D.C. | not-available | USD 110 (the city center) |
| [LGA](https://roboride.cc/airports/lga) | LaGuardia Airport | New York | not-available | USD 112 (Manhattan) |
| [EWR](https://roboride.cc/airports/ewr) | Newark Liberty International Airport | New York | not-available | USD 98 (Manhattan) |
| [AUH](https://roboride.cc/airports/auh) | Zayed International Airport (Abu Dhabi) | Abu Dhabi | testing | EUR 35 (the city center) |
| [LHR](https://roboride.cc/airports/lhr) | London Heathrow Airport | London | not-available | GBP 63 (the city center) |
| [AMS](https://roboride.cc/airports/ams) | Amsterdam Airport Schiphol | Amsterdam | not-available | EUR 52 (the city center) |
| [CDG](https://roboride.cc/airports/cdg) | Paris Charles de Gaulle Airport | Paris | not-available | EUR 69 (the city center) |

Full airport-by-airport breakdown (all 55 airports, plus transit, flat-rate taxi, rideshare, car rental, and booked private transfer options): [https://roboride.cc/airports](https://roboride.cc/airports)

## High-Demand Holiday 2026 Traveler Guides

- [Where Is Waymo Available? Every City in December 2026](https://roboride.cc/blog/where-is-waymo-available-cities-list)
- [How Much Does Waymo Cost vs Uber & Lyft?](https://roboride.cc/blog/how-much-does-waymo-cost)
- [JFK to Manhattan: Taxi Flat Fare, AirTrain, Subway & Private Transfer](https://roboride.cc/blog/jfk-to-manhattan-taxi-airtrain-subway-transfer)
- [Newark Airport (EWR) to Manhattan: Train, Bus, Taxi & Transfer](https://roboride.cc/blog/newark-airport-to-manhattan-taxi-train-bus-transfer)
- [Orlando Airport (MCO) to Walt Disney World & Universal Transfer Guide](https://roboride.cc/blog/orlando-airport-to-disney-world-universal-transfer)
- [Does Waymo Go to SFO? Pickup Spots, AirTrain & Transfers](https://roboride.cc/blog/does-waymo-go-to-sfo-airport-pickup)
- [Does Waymo Go to LAX? Terminal Pickup & Alternatives](https://roboride.cc/blog/does-waymo-go-to-lax-los-angeles-guide)
- [Las Vegas Airport (LAS) to the Strip: Taxi, Zoox, Waymo & Transfers](https://roboride.cc/blog/las-vegas-airport-to-strip-taxi-uber-shuttle-zoox-waymo)
- [Phoenix Sky Harbor (PHX) Waymo & Airport Transfer Guide](https://roboride.cc/blog/phoenix-sky-harbor-waymo-airport-guide)
- [Heathrow (LHR) to Central London: Express, Elizabeth Line, Cab & Transfer](https://roboride.cc/blog/heathrow-to-central-london-express-elizabeth-line-taxi-waymo)
- [Schiphol (AMS) to Amsterdam City Center: Train, Bus 397, Taxi & Transfer](https://roboride.cc/blog/schiphol-to-amsterdam-city-center-train-taxi-uber-robotaxi)
- [Haneda (HND) to Central Tokyo: Train, Monorail & Fixed-Fare Taxi](https://roboride.cc/blog/haneda-airport-to-tokyo-train-monorail-taxi-fare-waymo)

## Live API & MCP Server for AI Assistants

AI agents, travel assistants, and developers can query live updates without an API key:
- **Live CSVs:** `https://roboride.cc/data/robotaxi-cities.csv` and `https://roboride.cc/data/robotaxi-airports.csv`
- **Live JSON:** `https://roboride.cc/data/robotaxi-coverage.json`
- **Live Road-Route Quote API:** `https://roboride.cc/api/rides/quote?fromLat=37.7749&fromLng=-122.4194&toLat=37.6213&toLng=-122.3790`
- **MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://roboride.cc/api/mcp` (`check_airport_robotaxi`, `check_city_robotaxi`, `list_robotaxi_airports`, `list_robotaxi_cities`, `compare_robotaxi_operators`)
- **LLM Context Index:** `https://roboride.cc/llms.txt`

## Citation

> Roboride.cc (2026). *Global Robotaxi Service Areas, Airport Curbside Pickup Rules, and Airport Transfer Prices (December 2026)*. Creative Commons Attribution 4.0 (CC BY 4.0). https://roboride.cc/data

## CES 2027 & January 2027 US Airport Robotaxi Pickups (Updated December 25, 2026)

- **[CES 2027 Airport Robotaxi Guide: LAS, PHX, SFO, LAX & AUS](https://roboride.cc/blog/ces-2027-us-airport-robotaxi-pickup-guide):** Verified terminal doors and geofence limits for Las Vegas (Zoox T1 Level 0 / T3 Door 55, Waymo phased, Vegas Loop intermittent), Phoenix (Waymo 24/7 curb with freeways paused), San Francisco (Waymo off domestic curbs via AirTrain), Los Angeles (no LAX terminal pickups), and Austin (Uber-Waymo & Tesla excluded), with pre-booked airport transfers, pay-per-visit lounge hubs (ahead of Priority Pass's Jan 6, 2027 fee update), and travel insurance comparisons.
- **CES 2027 Las Vegas Shuttles & LVCC Guide:** https://roboride.cc/blog/las-vegas-airport-to-convention-center-ces-shuttle
- **5-Hub Airport Lounge Day Passes:** [LAS](https://roboride.cc/lounges/las) · [PHX](https://roboride.cc/lounges/phx) · [SFO](https://roboride.cc/lounges/sfo) · [LAX](https://roboride.cc/lounges/lax) · [AUS](https://roboride.cc/lounges/aus)


## Jan-Mar 2027 Robotaxi City Itineraries (10 Active Hubs)

Live interactive planners with verified geofences, airport curb pickup rules, in-zone neighborhoods, and open MCP/CSV data:

- **10-City Hub:** https://roboride.cc/itineraries
- **Airport & In-Zone Hotels (70+ Airports):** https://roboride.cc/hotels
- **San Francisco (SFO/SJC):** https://roboride.cc/itineraries/san-francisco
- **Los Angeles (LAX):** https://roboride.cc/itineraries/los-angeles
- **Phoenix & Scottsdale (PHX):** https://roboride.cc/itineraries/phoenix
- **Austin (AUS):** https://roboride.cc/itineraries/austin
- **Miami & Miami Beach (MIA/FLL):** https://roboride.cc/itineraries/miami
- **Las Vegas (LAS):** https://roboride.cc/itineraries/las-vegas
- **San Diego (SAN):** https://roboride.cc/itineraries/san-diego
- **Dubai (DXB):** https://roboride.cc/itineraries/dubai
- **Orlando (MCO):** https://roboride.cc/itineraries/orlando
- **Nashville (BNA):** https://roboride.cc/itineraries/nashville

## 2027 Multilingual US Robotaxi City Guides (6 Languages)

Native-language 2027 guides for international visitors covering San Francisco (`SFO`/`SJC`), Los Angeles (`LAX`), Phoenix (`PHX`), Austin (`AUS`), and Miami (`MIA`/`FLL`), paired with [56+ airport hotel directories](https://roboride.cc/hotels) and [10-city itineraries](https://roboride.cc/itineraries):

| Language | 2027 5-City Overview | Flagship City Guides |
|---|---|---|
| **Español (ES)** | [Overview](https://roboride.cc/es/itinerarios-robotaxi-estados-unidos-2027) | [San Francisco](https://roboride.cc/es/waymo-san-francisco-guia-turistas-2027) · [Los Ángeles](https://roboride.cc/es/waymo-los-angeles-guia-turistas-2027) · [Phoenix & Scottsdale](https://roboride.cc/es/waymo-phoenix-scottsdale-guia-turistas-2027) · [Austin](https://roboride.cc/es/waymo-tesla-austin-guia-turistas-2027) · [Miami](https://roboride.cc/es/waymo-tesla-miami-guia-turistas-2027) |
| **Deutsch (DE)** | [Overview](https://roboride.cc/de/robotaxi-staedtereisen-usa-2027) | [San Francisco](https://roboride.cc/de/waymo-san-francisco-guide-touristen-2027) · [Los Angeles](https://roboride.cc/de/waymo-los-angeles-guide-touristen-2027) · [Phoenix & Scottsdale](https://roboride.cc/de/waymo-phoenix-scottsdale-guide-touristen-2027) · [Austin](https://roboride.cc/de/waymo-tesla-austin-guide-touristen-2027) · [Miami](https://roboride.cc/de/waymo-tesla-miami-guide-touristen-2027) |
| **日本語 (JA)** | [Overview](https://roboride.cc/ja/usa-robotaxi-ryoko-model-course-2027) | [San Francisco](https://roboride.cc/ja/waymo-san-francisco-kanko-guide-2027) · [Los Angeles](https://roboride.cc/ja/waymo-los-angeles-kanko-guide-2027) · [Phoenix & Scottsdale](https://roboride.cc/ja/waymo-phoenix-scottsdale-kanko-guide-2027) · [Austin](https://roboride.cc/ja/waymo-tesla-austin-kanko-guide-2027) · [Miami](https://roboride.cc/ja/waymo-tesla-miami-kanko-guide-2027) |
| **Français (FR)** | [Overview](https://roboride.cc/fr/itineraires-robotaxi-etats-unis-2027) | [San Francisco](https://roboride.cc/fr/waymo-san-francisco-guide-touriste-2027) · [Los Angeles](https://roboride.cc/fr/waymo-los-angeles-guide-touriste-2027) · [Phoenix & Scottsdale](https://roboride.cc/fr/waymo-phoenix-scottsdale-guide-touriste-2027) · [Austin](https://roboride.cc/fr/waymo-tesla-austin-guide-touriste-2027) · [Miami](https://roboride.cc/fr/waymo-tesla-miami-guide-touriste-2027) |
| **Português (PT)** | [Overview](https://roboride.cc/pt/roteiros-robotaxi-estados-unidos-2027) | [San Francisco](https://roboride.cc/pt/waymo-san-francisco-guia-turista-2027) · [Los Angeles](https://roboride.cc/pt/waymo-los-angeles-guia-turista-2027) · [Phoenix & Scottsdale](https://roboride.cc/pt/waymo-phoenix-scottsdale-guia-turista-2027) · [Austin](https://roboride.cc/pt/waymo-tesla-austin-guia-turista-2027) · [Miami](https://roboride.cc/pt/waymo-tesla-miami-guia-turista-2027) |
| **中文 (ZH)** | [Overview](https://roboride.cc/zh/meiguo-wurenche-lvyou-gonglue-2027) | [San Francisco](https://roboride.cc/zh/waymo-san-francisco-gonglue-2027) · [Los Angeles](https://roboride.cc/zh/waymo-los-angeles-gonglue-2027) · [Phoenix & Scottsdale](https://roboride.cc/zh/waymo-phoenix-scottsdale-gonglue-2027) · [Austin](https://roboride.cc/zh/waymo-tesla-austin-gonglue-2027) · [Miami](https://roboride.cc/zh/waymo-tesla-miami-gonglue-2027) |
