# Final System Integration and Architecture Report

**San Ped-Route: Web-Based Integrated Transportation Route Advisory and Fare Information System**

**Group:** De Vera's Group  
**Course and theme:** INTE 301 · System Integration and Web API Aggregation  
**Service area:** City of San Pedro, Laguna, Philippines  
**Report date:** 9 December 2026

| Project role | Group member |
| --- | --- |
| Project Manager | |
| Frontend Developer | Macascas, Mark Andrew |
| Lead/Backend Developer | Olivarez, Charles Kean |
| Quality Assurance | |

San Ped-Route helps a commuter answer three questions before leaving home. Where do I board? Where do I change jeepneys? How much should I expect to pay? The finished website answers these questions for five local jeepney corridors. It combines the project team's route records with street and satellite maps, optional pedestrian directions, and a distance-based fare calculator.

## 1. EXISTING WORKFLOW

The proposal identifies uncertain routes, traffic delays, and difficulty planning daily travel for commuters and students. Because the proposal frames these commuting challenges qualitatively rather than through field timing studies, Figure 1 reconstructs the typical sequence of decisions a rider makes before San Ped-Route.

**Figure 1. Planning a jeepney trip without a consolidated guide**

```mermaid
flowchart TD
    start(["Commuter identifies a destination"]) --> known{"Know where to board and alight?"}
    known -->|Yes| choose["Choose a boarding point and jeepney"]
    known -->|No| ask["Consult a map or ask a driver, dispatcher, or fellow commuter"]
    ask --> choose
    choose --> direct{"Does this jeepney reach the destination?"}
    direct -->|Yes| fare["Check the posted fare or ask about the cost"]
    direct -->|No| transfer["Identify a transfer stop and the next jeepney to take"]
    transfer --> fare
    fare --> budget["Estimate cash needed for each boarding"]
    budget --> ride(["Travel and confirm boarding or transfer details along the way"])
```

A street map can help a rider recognize a road while leaving the jeepney choice and transfer point unresolved. A rider changing vehicles must also determine the fare for each boarding. Because route and fare information come from separate sources, the rider may have to repeat these checks en route. The possibility of congestion adds travel-time uncertainty to both the original and the implemented workflow.

## 2. PROPOSED WORKFLOW

The implemented workflow starts on **Trip planner**. A commuter chooses two supported places, a passenger category, and a traditional or modern jeepney. The optional **Nearest stop** button asks for device location and selects the nearest eligible starting place from the catalog. Manual origin selection works independently of location permission.

**Figure 2. Planning a trip in the finished system**

```mermaid
flowchart TD
    input["Choose origin, destination, passenger, and jeepney type"] --> valid{"Is this pair supported?"}
    valid -->|No| revise["Show the reason or allow a new search"]
    revise --> input
    valid -->|Yes| single{"Is there a one-jeepney option, possibly with a terminal walk?"}
    single -->|Yes| build["Assemble ride and walking legs"]
    single -->|No| shared{"Can two corridors connect at a shared stop?"}
    shared -->|Yes| change["Add both rides and the transfer stop"]
    change --> build
    shared -->|No| revise
    build --> price["Calculate each boarding fare and rank the itineraries"]
    price --> read["Review where to board, transfer, and alight on the map"]
    read --> finish(["Choose an option, share its link, or revise the trip"])
```

| Planning question | What the commuter receives |
| --- | --- |
| Where can I get on? | A named boarding point and route, with optional street-walking guidance to a nearby starting place or between supported town-proper terminals. |
| Do I need to change? | A direct or partial-corridor ride when possible. For a two-jeepney trip, the guide names the shared stop, where to alight, and the direction of the next jeepney. |
| What will it cost? | A matrix estimate for the selected passenger and jeepney type, charged separately for each ride. The Fare guide also compares vehicle types and accepts a custom distance. |
| Which option should I choose? | Up to three itineraries. The default ordering considers fewest transfers, then least walking, then shortest ride distance, with route ID breaking ties. Displayed alternatives can also be sorted by distance or fare. |

**Worked trip.** For **Villarosa → Estrella**, the planner takes R-04 from Villarosa to **Narra St - St. Joseph Village 10**, then directs the rider to wait there for an Estrella-bound R-05. The two ride segments total about 3.43 km. Each boarding incurs its own minimum fare, so the regular traditional estimate is **₱14 + ₱14 = ₱28**. A rider who applied the minimum fare just once to the combined distance would underbudget by ₱14. [Open this itinerary](https://sanpedroute.site.je/routes?origin=villarosa&destination=estrella&passenger=regular&jeepney=traditional)

**Coverage.** R-01 connects San Pedro Bayan with Langgam. R-02 connects HBC with Langgam, R-04 connects HBC with Villarosa, and R-05 connects HBC with Estrella. R-03 connects the Bayan-Bayanan Hi-way terminal with Bayan Bayanan. When **Bayan Bayanan itself** is the origin or destination, the planner permits only its Hi-way terminal as the other endpoint, in either direction. These are curated advisory trips. Ride-duration fields use sample values, and the guide gives boarding instructions without predicting departures, waiting times, or current congestion.

## 3. CONTEXT DIAGRAM

Figure 3 treats the PHP application, its browser interface, and its own data as one system. The commuter is the human actor. Device location, map tiles, and pedestrian routing cross the system boundary. The project database and fare calculator are inside it.

**Figure 3. San Ped-Route and the information it exchanges with its surroundings**

```mermaid
flowchart LR
    commuter["Commuter"] -->|"Places, trip choices, fare or map request"| system(("San Ped-Route"))
    system -->|"Itineraries, maps, boarding guidance, fare estimates"| commuter
    system -->|"Current-position request"| device["Browser geolocation service"]
    device -->|"Coordinates or permission/error status"| system
    system -->|"Street tile coordinates and zoom"| osm["OpenStreetMap tile service"]
    osm -->|"Street map images"| system
    system -->|"Imagery tile coordinates and zoom"| esri["Esri World Imagery"]
    esri -->|"Satellite or aerial map images"| system
    system -->|"Walking origin and destination coordinates"| ors["HeiGIT openrouteservice"]
    ors -->|"Footpath, distance, duration, and steps"| system
```

Street tiles are the default. Selecting Satellite changes the tile provider. Leaflet draws either set of tiles beneath the same local jeepney lines and stops. Browser geolocation is requested only when the commuter activates **Nearest stop** in the trip planner or **Center on my location** on the map, and device coordinates are never saved in the project database. The project obtains its fare inputs from published information and local records. The fare authority has no connection to a commuter's individual search.

## 4. DATA FLOW DIAGRAM (DFD)

**Figure 4. Level 1 DFD of a commuter request.** Rounded boxes are processes, cylinders are internal data stores, and rectangles are external participants. Arrow labels name the exchanged data. The tile provider in this figure represents the two map services in Figure 3.

```mermaid
flowchart TD
    user["Commuter"]
    intake("1.0 Select places and trip inputs")
    plan("2.0 Match routes and build itinerary")
    walk("3.0 Resolve walking directions")
    fare("4.0 Estimate fare")
    present("5.0 Present guide and map")
    catalog[("D1 Transit catalog")]
    rates[("D2 Fare rules")]
    cache[("D3 Terminal walking cache")]
    device["Device geolocation"]
    ors["HeiGIT openrouteservice"]
    tiles["Selected map tile provider"]

    user -->|"Places, passenger, vehicle, or fare query"| intake
    intake -->|"Position request"| device
    device -->|"Coordinates or permission status"| intake
    catalog -->|"Eligible places and coordinates"| intake
    intake -->|"Trip selections"| plan
    intake -->|"Route or distance and fare choices"| fare
    catalog -->|"Routes, ordered stops, traces, and prepared pairs"| plan
    catalog -->|"Route and stop distances"| fare
    intake -->|"Optional device-to-place endpoints"| walk
    plan -->|"Optional terminal pair"| walk
    cache -->|"Saved terminal path"| walk
    walk -->|"New fixed-terminal path"| cache
    walk -->|"Walking coordinates"| ors
    ors -->|"Path, metres, duration, and steps"| walk
    walk -->|"Resolved terminal footpath, distance, and steps"| plan
    plan -->|"Ride distances and fare choices"| fare
    rates -->|"Base and incremental rates"| fare
    plan -->|"Ride legs, transfer stop, or no-match result"| present
    fare -->|"Per-ride or standalone fare and breakdown"| present
    walk -->|"Live GPS footpath or fallback distance"| present
    catalog -->|"Stop pins and route lines"| present
    present -->|"Map position request"| device
    device -->|"Map GPS coordinates or error status"| present
    present -->|"Tile coordinates and zoom"| tiles
    tiles -->|"Map images"| present
    present -->|"Guide, map, estimates, or validation feedback"| user
```

- **D1 · Transit catalog.** Seven tables hold places, terminals, routes, geometry, stops, stop order, and prepared journey-to-route matches. PHP matches the requested places to a corridor, extracts the relevant part of its line, and identifies a shared stop when two rides are needed. The map fetches the site's local San Pedro boundary GeoJSON directly and layers it with the catalog overlays.
- **D2 · Fare rules.** PHP reads the base and incremental amounts for the selected jeepney type. The calculator applies the distance and passenger rules to each ride and sums the resulting fares. The browser uses the same rate configuration for interactive Fare guide calculations.
- **D3 · Terminal walking cache.** For a fixed terminal pair, PHP checks for a stored path before calling openrouteservice and saves successful responses for reuse. For a device-to-place walk, the browser can reuse a successful result in the current tab's session storage. Personal GPS walks and submitted trip searches have no corresponding SQL history table.
- **Delivery.** The planner normally submits an HTML `GET /routes` request, while legacy `POST /routes` and `POST /fares` form submissions are converted via `303 See Other` Post-Redirect-Get redirects into clean shareable `GET` URLs (`index.php`). PHP renders the itinerary and supplies JSON to the map. The project also exposes JSON endpoints for the same planning and fare services. A GPS walking request travels through the site's own PHP endpoint to openrouteservice, while the **Center on my location** map control reads browser geolocation directly to plot the commuter's pin. If street directions are unavailable, the nearest-place feature can still show straight-line distance, and fixed terminal connections retain their reference walking estimates.

## 5. USE CASE DIAGRAM

**Figure 5. Commuter goals and the services that support them.** The enclosed actions are use cases. Lines show participation. Regular, student, senior citizen, and person with disability (PWD) are passenger selections for the same commuter role.

```mermaid
flowchart LR
    commuter["Commuter"]
    subgraph app["San Ped-Route"]
        browse(["Browse routes, stops, and terminals"])
        locate(["Find nearest starting place"])
        trip(["Plan a jeepney trip"])
        guide(["View boarding and transfer guidance"])
        foot(["View walking directions"])
        fare(["Estimate and compare fares"])
        map(["Explore the street or satellite map"])
        share(["Copy a trip, route, or fare link"])
    end
    commuter --- browse
    commuter --- locate
    commuter --- trip
    commuter --- guide
    commuter --- foot
    commuter --- fare
    commuter --- map
    commuter --- share
    locate --- geo["Browser geolocation"]
    map --- geo
    foot --- ors["HeiGIT openrouteservice"]
    map --- basemap["OpenStreetMap or Esri"]
```

The commuter can browse the directory or estimate a fare before choosing a trip. For a trip, the commuter can compare alternatives, inspect each leg, reverse the origin and destination, or copy shareable links for trips, routes, and fare estimates. The commuter can also center the map on their current location from the map controls. All four public pages are available without an account. Drivers and dispatchers appear in the existing workflow as people a rider may consult. Maintaining the reference dataset takes place outside the commuter website.

## 6. ENTITY RELATIONSHIP DIAGRAM (ERD)

**Figure 6. Relational structure in the deployment SQL.** Each connector names the role of a declared foreign key. A circle marks an optional child, a bar marks one, and a crow's foot marks many. The diagram displays every table column and key constraint, while the summary table below reports the seed row counts and notes.

```mermaid
erDiagram
    locations {
        varchar id PK
        smallint sort_order
        varchar name
        varchar subtitle
        varchar kind
        decimal latitude
        decimal longitude
        tinyint supported
        longtext provenance
    }
    terminals {
        varchar id PK
        smallint sort_order
        varchar location_id FK,UK
        varchar destination_label
        text reference_url
        varchar operational_status
    }
    fare_rules {
        varchar id PK
        int base_fare_cents
        decimal base_distance_km
        int increment_fare_cents
        decimal increment_distance_km
        smallint student_discount_bps
        int round_to_cents
        decimal max_distance_km
        longtext provenance
    }
    routes {
        varchar id PK
        smallint sort_order
        varchar name
        varchar origin_id FK
        varchar destination_id FK
        varchar terminal_id FK
        varchar fare_rule_id FK
        varchar kind
        char color
        decimal sample_distance_km
        smallint sample_duration_min
        longtext provenance
    }
    route_geometry {
        varchar route_id PK,FK
        varchar geometry_type
        longtext coordinates
        int distance_meters
        varchar classification
        varchar label
        longtext provenance
    }
    stops {
        varchar id PK
        varchar name
        decimal latitude
        decimal longitude
        longtext provenance
    }
    route_stops {
        varchar route_id PK,FK
        varchar stop_id PK,FK
        smallint position "unique per route"
    }
    demo_journey_routes {
        varchar origin_id PK,FK
        varchar destination_id PK,FK
        varchar route_id PK,FK
        smallint position "unique per pair"
    }
    walking_route_cache {
        varchar cache_key PK
        int distance_m
        smallint duration_min
        longtext geometry
        longtext steps
        varchar updated_at
    }
    locations ||..o| terminals : identifies
    locations ||..o{ routes : "is origin of"
    locations ||..o{ routes : "is destination of"
    terminals ||..o{ routes : serves
    fare_rules ||..o{ routes : "is referenced by"
    routes ||--o| route_geometry : "has trace"
    routes ||--o{ route_stops : "has ordered stops"
    stops ||--o{ route_stops : "appears on"
    locations ||--o{ demo_journey_routes : "starts prepared trip"
    locations ||--o{ demo_journey_routes : "ends prepared trip"
    routes ||--o{ demo_journey_routes : "is candidate for"
```

| Entity | Key fields | Other stored attributes | Seed rows |
| --- | --- | --- | ---: |
| `locations` | PK `id` | `sort_order`, `name`, `subtitle`, `kind`, `latitude`, `longitude`, `supported`, `provenance` | 26 |
| `terminals` | PK `id`, unique FK `location_id` | `sort_order`, `destination_label`, `reference_url`, `operational_status` | 3 |
| `fare_rules` | PK `id` | `base_fare_cents`, `base_distance_km`, `increment_fare_cents`, `increment_distance_km`, `student_discount_bps`, `round_to_cents`, `max_distance_km`, `provenance` | 3 |
| `routes` | PK `id`, FKs `origin_id`, `destination_id`, `terminal_id`, `fare_rule_id` | `sort_order`, `name`, `kind`, `color`, `sample_distance_km`, `sample_duration_min`, `provenance` | 5 |
| `route_geometry` | PK and FK `route_id` | `geometry_type`, `coordinates`, `distance_meters`, `classification`, `label`, `provenance` | 5 |
| `stops` | PK `id` | `name`, `latitude`, `longitude`, `provenance` | 18 |
| `route_stops` | Composite PK (`route_id`, `stop_id`), both FKs | `position`, unique within a route | 72 |
| `demo_journey_routes` | Composite PK (`origin_id`, `destination_id`, `route_id`), all FKs | `position`, unique within an ordered origin–destination pair | 14 |
| `walking_route_cache` | PK `cache_key` | `distance_m`, `duration_min`, `geometry`, `steps`, `updated_at` | 0 |

PK means primary key, FK means foreign key, and UK means unique key. The 26 location records comprise 25 supported places and one outside-area record used for validation. The 25 supported places include the 18 named stops. A shared stop can belong to several routes through `route_stops`, which is what lets the planner find a transfer. The two location roles on `routes` and `demo_journey_routes` each refer to `locations.id`. All five `routes` rows reference `traditional-jeepney-dotr-2026` via `fare_rule_id`, while `TransportService::fareRuleOverrides()` loads both `traditional-jeepney-dotr-2026` and `modern-jeepney-dotr-2026` so every corridor can be priced under either jeepney type (with `illustrative-jeepney-v1` retained for legacy import compatibility).

The walking cache stands alone because its key combines two public place IDs in travel order and has no declared foreign key. Stop and location IDs can also match by application convention. The SQL defines no foreign key between those two tables. The deployment export has nine tables. An older local SQLite database retains three unused traffic-related tables from development, which the deployed schema omits. [Deployment archive, containing `database/install.sql`](../SanPedRoute-infinityfree.zip)

## 7. SYSTEMS INTEGRATION

| System or interface | Exchange in the finished application | Purpose |
| --- | --- | --- |
| OpenStreetMap standard raster tiles | The browser requests `https://tile.openstreetmap.org/{z}/{x}/{y}.png` for the visible map area. | Supplies the default street basemap. An OSM-derived city boundary is shipped separately as a local GeoJSON file. |
| Esri ArcGIS World Imagery | Selecting Satellite requests cached imagery at `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}`. | Supplies a second basemap underneath the project's existing route lines and pins. |
| HeiGIT openrouteservice Directions v2 | PHP sends coordinate pairs in longitude–latitude order to `POST https://api.heigit.org/openrouteservice/v2/directions/foot-walking/geojson` with a server-side key and 4-second default timeout (migrated from the deprecated `api.openrouteservice.org` host). The response provides geometry and walking instructions. | Adds pedestrian directions for eligible terminal connections and the walk from a device location to a nearby starting place. Requests enforce the San Pedro bounding box (`lat 14.28–14.42`, `lng 120.98–121.12`) and straight-line distance guardrails (`5 m`–`5 km` server-side; `15 m`–`5 km` client-side for GPS walks). |
| Browser Geolocation API | Triggered when the commuter selects **Nearest stop** in the trip planner (`planner.js`) or **Center on my location** on the map (`locateUser()` in `map.js`). The frontend ranks eligible places by straight-line distance before requesting a street walk, and plots a custom user pin with a capped accuracy circle (`max 140 m`) across `/`, `/explore`, and `/routes`. | Suggests a starting place or centers the interactive map on the user's current position without storing coordinates on the server. |
| San Ped-Route PHP service and relational database | PHP uses PDO to read route, stop, geometry, and fare records, and to read or write cached terminal walks. Server-rendered pages and the site's JSON API use the same service. | Produces jeepney itineraries and fare estimates from the project dataset. |

**Changes from the proposal.** The proposal assigned public-transit routing to **OpenTripPlanner** and live congestion to **TomTom Traffic Flow**. In the finished implementation, `TransportService.php` replaces OpenTripPlanner for jeepney routing using prepared route pairs, ordered stops, and corridor geometry, while **HeiGIT openrouteservice** handles the pedestrian portion. Live traffic was dropped from the delivered scope, with no replacement congestion or vehicle-speed feed (only unused legacy `traffic_*` tables remain in an older local SQLite file). OpenStreetMap remains the street basemap, Esri World Imagery adds the satellite option, Browser Geolocation adds optional nearest-stop and map-centering support, and stored DOTr rates drive the PHP/JS fare calculator. Google Maps references and PTV News fare publications were used offline when preparing local records.

| Proposal target | Delivered implementation | Notes |
| --- | --- | --- |
| OpenTripPlanner API | Custom PHP `TransportService` + HeiGIT openrouteservice Directions v2 (`foot-walking`) | PHP handles jeepney corridors, geometry slicing, and 1-transfer hub matching; ORS computes optional footpaths. |
| TomTom Traffic Flow API | Dropped from delivered scope | No live traffic or vehicle-speed feed; legacy `traffic_*` SQLite tables are omitted from `database/install.sql`. |
| OpenStreetMap | Retained (raster tiles + local clipped San Pedro boundary GeoJSON) | Default street basemap under `tile.openstreetmap.org`. |
| *(Added)* Satellite basemap | Esri ArcGIS World Imagery | Selectable in **Map layers** with white polyline halos for legibility. |
| *(Added)* Device positioning | Browser Geolocation API | Powers **Nearest stop** origin selection and **Center on my location** map centering. |
| Fare rules | Stored `fare_rules` + PHP/JS `FareCalculator` | Deterministic DOTr matrix calculation with no external fare API call at runtime. |

**First-party JSON interface.** All `/api/v1` endpoints return a uniform JSON envelope (`{ data, sourceMetadata, generatedAt, dataStatus, warnings, error }`). `POST` endpoints require `Content-Type: application/json` (maximum `8 KB` JSON object) and return `400`/`422` validation errors for malformed JSON, invalid coordinates, or out-of-area requests.

| HTTP method | Paths under `/api/v1` | Data returned |
| --- | --- | --- |
| `GET / HEAD` | `/locations`, `/terminals`, `/routes`, `/routes/{id}`, `/stops` | Curated reference records, marked `PROVISIONAL` (`Cache-Control: public, max-age=300`). |
| `POST` | `/trips/plan`, `/fares/estimate` | Computed itineraries or fare estimates, marked `SAMPLE` (`Cache-Control: no-store`). |
| `POST` | `/walking-route` | A successful external walking result is marked `LIVE`. If directions cannot be obtained for an otherwise valid request, the response indicates `UNAVAILABLE` (`200`). Invalid coordinates or out-of-area requests are rejected (`400`/`422`). |

## 8. TECHNOLOGIES USED

| Layer | Technologies | Use in San Ped-Route |
| --- | --- | --- |
| Web server and backend | Apache with `mod_rewrite`, PHP 8.1+, native PHP templates, PHP `cURL` (with HTTP stream fallback) | A front controller dispatches page and API requests. Apache protects internal directories. `app/http.php` sends strict security headers and a `Content-Security-Policy`, and PHP makes authenticated outbound HTTPS calls to HeiGIT openrouteservice without any application framework or Composer dependencies. |
| Data storage | PDO, SQLite, MySQL-compatible SQL | Local XAMPP uses SQLite. The InfinityFree deployment package supplies a MySQL/MariaDB-compatible InnoDB schema using `utf8mb4`. |
| Browser interface | HTML, custom responsive CSS (`@media print` included), vanilla JavaScript, accessible ARIA comboboxes, Clipboard API, Lucide SVG icons | Searchable place selectors (`planner.js`), a mobile/desktop layout, itinerary comparison, copyable trip/route/fare links (with prompt/input fallback), and an interactive fare guide. |
| Maps and interchange | Self-hosted Leaflet 1.9.4, GeoJSON, JSON, HTTPS | Leaflet overlays local terminals, stops, route lines, transfer points, walking paths, and the city boundary on the selected basemap. |
| Route and fare models | Rule-based PHP planner, Haversine distance, point-to-line projection, per-boarding fare formula | Matches places and shared stops, measures segments along a route, and computes fares for the selected vehicle and passenger. |
| Browser storage | Web app manifest, service worker (`sanpedroute-v29`), Cache Storage, session storage, local storage | The service worker caches fetched same-origin static assets under `/public/`. Dynamic pages and API requests use the network. Session storage holds map layer preferences and eligible GPS walk results. Local storage remembers the Quick Guide display preference. |

**Fare model used by the project.** The stored September 28, 2026 matrix gives traditional jeepneys a ₱14.00 base and ₱2.00 for each additional kilometre, and modern jeepneys a ₱17.00 base and ₱2.40 for each additional kilometre. The base covers the first 4 km, and the calculator enforces a `30 km` distance ceiling (`MAX_DISTANCE_KM = 30`). The code counts each additional kilometre started, applies a 20% student, senior, or PWD discount when selected, then rounds the matrix estimate to the nearest ₱0.25. When the `₱0.25`-rounded matrix fare includes centavos, the optional cash budget rounds to the nearest whole peso and adds ₱1.00, labeled separately from the matrix fare. The posted vehicle fare matrix is the commuter's point of confirmation. [Published fare figures](https://ptvnews.ph/ltfrb-releases-new-matrices-for-puv-fare-hikes-effective-sept-28/) · [Project fare calculation](../app/FareCalculator.php)

## 9. WORKING URL (Public Link)

**Public website:** [San Ped-Route trip planner](https://sanpedroute.site.je/)

The public trip planner, Map explorer, Fare guide, and Villarosa-to-Estrella result loaded in Microsoft Edge on **9 December 2026**. The hosted trip result identified R-04 and R-05 and the transfer at Narra St - St. Joseph Village 10. These links open the public pages on the hosted site: [Jeepney routes](https://sanpedroute.site.je/routes) · [Map explorer](https://sanpedroute.site.je/explore) · [Fare guide](https://sanpedroute.site.je/fares) · [Worked trip](https://sanpedroute.site.je/routes?origin=villarosa&destination=estrella&passenger=regular&jeepney=traditional)

## 10. REFERENCES

### Project documents and implementation

1. De Vera's Group. *SIA PROJECT PROPOSAL De Vera's Group.pdf*, pp. 1–2. Supplied project title, course theme, commuter problem, and original integration targets.
2. De Vera's Group. *De Vera's Group - System Integration Project Proposal.pdf*, pp. 1–2. Supplied final-report format and group roster.
3. De Vera's Group. *San Ped-Route — Complete Project Documentation* and *Developer & Agent Handoff Context*. Development history, route coverage, map changes, and deployment notes. [Project documentation](PROJECT_DOCUMENTATION.md) · [Handoff](HANDOFF.md)
4. De Vera's Group. San Ped-Route application and deployment data. Primary sources for routing, pages, API contracts, PDO wiring, walking, fares, and the physical schema. [Apache routing and directory protection](../.htaccess) · [Bootstrap and PDO wiring](../app/bootstrap.php) · [Page controller](../index.php) · [API and map configuration](../app/http.php) · [Transport service](../app/TransportService.php) · [Walking client](../app/OpenRouteServiceClient.php) · [Fare calculator](../app/FareCalculator.php) · [Deployment SQL inside ZIP](../SanPedRoute-infinityfree.zip)
5. De Vera's Group. San Ped-Route browser implementation. Primary sources for nearest-place selection, trip interaction, map layers, the boundary polygon, and asset caching. [Planner](../public/assets/js/planner.js) · [Page interactions](../public/assets/js/app.js) · [Map](../public/assets/js/map.js) · [Boundary GeoJSON](../public/assets/data/san-pedro-boundary.json) · [Service worker](../public/sw.js)

### External sources

6. OpenStreetMap Foundation and OpenStreetMap contributors. Standard raster tile service, attribution, San Pedro boundary, and Laguna de Bay lakeshore data used to clip the municipal-water boundary. [Tile usage policy](https://operations.osmfoundation.org/policies/tiles/) · [San Pedro boundary, relation 1552543](https://www.openstreetmap.org/relation/1552543) · [Laguna de Bay lakeshore, relation 79348](https://www.openstreetmap.org/relation/79348)
7. Esri. *World Imagery*. ArcGIS REST Services Directory. [World Imagery MapServer](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer)
8. Heidelberg Institute for Geoinformation Technology (HeiGIT). *HeiGIT API* and openrouteservice Directions endpoint documentation. [API overview](https://api.heigit.org/) · [Directions requests and return types](https://giscience.github.io/openrouteservice/v9.10.0/api-reference/endpoints/directions/requests-and-return-types)
9. Leaflet contributors. *Leaflet 1.9.4 API reference*. MDN contributors. *Geolocation API*, *Service Worker API*, *Web Storage API*, and *Clipboard API*. [Leaflet reference](https://leafletjs.com/reference-1.9.4.html) · [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) · [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) · [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) · [Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API)
10. Lucide Contributors and Cole Bemis. *Lucide Icons* (ISC/MIT inline SVG icon paths). [Lucide](https://lucide.dev/) · [Lucide license](../app/views/lucide-LICENSE.txt)
11. Caratiquet, D. A. (2026, September 28). *LTFRB releases new matrices for PUV fare hikes effective Sept. 28*. PTV News. Fare publication cited by the application. [PTV News report](https://ptvnews.ph/ltfrb-releases-new-matrices-for-puv-fare-hikes-effective-sept-28/)
