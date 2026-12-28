# Cerca Madrid — Architecture

This document describes the current implementation in the repository. It is not a target or future-state architecture.

## High-level flow

```mermaid
flowchart LR
    visitor["Visitor"]
    browser["Browser"]
    react["React UI<br/>Vite"]
    api["Spring Boot REST API"]
    controller["HelpPlaceController"]
    service["HelpPlaceService"]
    rules["OpeningRules<br/>Madrid-time logic"]
    repository["HelpPlaceRepository<br/>Spring Data JPA"]
    database[("H2 in-memory DB<br/>development profile")]
    seed["DevDataLoader<br/>fictional TEST records"]
    clock["Clock<br/>Europe/Madrid"]
    maps["Google Maps<br/>external directions"]

    visitor --> browser
    browser --> react
    react -->|"GET /api/places?openNow=true<br/>and optional type"| api
    react -->|"If no open result:<br/>GET /api/places/next-opening"| api
    api --> controller
    controller --> service
    service --> repository
    service --> rules
    service --> clock
    repository --> database
    seed -->|"Loads only with dev profile"| repository
    react -->|"Destination coordinates only"| maps
```

## Request lifecycle

1. The React interface requests places with `openNow=true` and an optional service-type filter.
2. During local development, Vite forwards `/api` requests to the Spring Boot server at `http://localhost:8080`.
3. `HelpPlaceController` receives the HTTP request and delegates the work to `HelpPlaceService`.
4. The service loads places through `HelpPlaceRepository`. When the request asks for open places, it evaluates the schedules with `OpeningRules` using the injected Madrid-time `Clock`.
5. The controller returns response DTOs as JSON. The frontend displays the open places.
6. If the open-places response is empty, the frontend makes a separate request to `/api/places/next-opening`. A `404` from this endpoint means no future opening is available for the selected type; it is handled as an empty state, not as a server failure.
7. Directions are ordinary links to Google Maps using the place's destination coordinates. The app does not request or transmit the visitor's location.

## Backend responsibilities

| Component | Responsibility |
| --- | --- |
| `HelpPlaceController` | HTTP endpoints and request parameters under `/api/places`. |
| `HelpPlaceService` | Use-case logic: type filtering, open-now results and next-opening selection. |
| `OpeningRules` | Determines whether a place is open and calculates its next opening time, including overnight and 24-hour schedules. |
| `HelpPlaceRepository` | Loads `HelpPlace` entities and their schedules through Spring Data JPA. |
| `HelpPlace` / `Schedule` | JPA entities; one help place can have multiple schedule rows. |
| `ClockConfig` | Provides a shared `Clock` fixed to the `Europe/Madrid` zone. Tests can replace it with a fixed clock. |
| `DevDataLoader` | Loads six clearly fictional `TEST` records only when the `dev` profile is active. |

## Development database and data safety

The current application configuration activates the `dev` profile and uses an H2 in-memory database (`jdbc:h2:mem:madridhelp`). The database is recreated when the application stops. `DevDataLoader` inserts fictional records intended to exercise the schedule rules.

**These records do not represent real services.** No verified live directory is connected, and the application must not be used to find real support services. A production data source, verification process, update workflow and deployment configuration remain future work.

## Frontend responsibilities

The React application:

- lets visitors filter by service category;
- requests places that are open now;
- requests the next opening when the selected category has no open results;
- displays opening hours, access notes and last-updated information supplied by the API;
- creates a Google Maps destination link from each place's coordinates.

The current Vite proxy is a local-development convenience. A production hosting and API routing setup has not yet been documented as implemented.

## Source locations

- Frontend: `frontend/src/App.jsx`
- Local API proxy: `frontend/vite.config.js`
- REST controller: `src/main/java/com/madridhelp/controller/HelpPlaceController.java`
- Business logic: `src/main/java/com/madridhelp/service/HelpPlaceService.java`
- Schedule rules: `src/main/java/com/madridhelp/service/OpeningRules.java`
- Data access: `src/main/java/com/madridhelp/repository/HelpPlaceRepository.java`
- Time configuration: `src/main/java/com/madridhelp/config/ClockConfig.java`
- Development seed data: `src/main/java/com/madridhelp/config/DevDataLoader.java`
- Database configuration: `src/main/resources/application.properties`
