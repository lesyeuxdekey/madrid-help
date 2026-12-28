# Cerca Madrid

[![CI](https://github.com/lesyeuxdekey/madrid-help/actions/workflows/ci.yml/badge.svg)](https://github.com/lesyeuxdekey/madrid-help/actions/workflows/ci.yml)

**Help open now in Madrid.** A web app concept to help people experiencing homelessness find nearby food, shelter, shower and clothing resources that are open at the time they search. The experience is designed to be quick, readable and usable without creating an account.

> [!WARNING]
> **Prototype — do not use to find real help.** All place records currently loaded by the development profile are fictional test data (their names start with `TEST`). No verified, live service directory is connected yet. Do not rely on this application to locate support or make decisions about access to services.

> [!NOTE]
> **Independent project.** Cerca Madrid is not an official service and is not affiliated with the City Council of Madrid.

## Project status

The project is being developed iteratively in Scrum-style sprints.

| Area | Status | Notes |
| --- | --- | --- |
| Backend API | Done | List places, filter by type, check current opening status and find the next opening. |
| Opening-hours logic | Done | Supports multiple daily slots, overnight schedules and 24-hour opening. |
| React frontend | In progress | Main mobile experience, filters, next-opening state and directions are implemented; wide-screen responsive grid remains. |
| Verified real-world data | Planned | Requires importing and checking official source data, with clear attribution and update dates. |
| Organisation update flow | Planned | An optional way for organisations to maintain their own information. |

## Why this project?

Information about support services can be spread across different websites and may be difficult to check quickly. Cerca Madrid explores a focused question:

**“What support options are open now, and when does the next one open?”**

The product is guided by a few principles:

- **No account needed** for someone looking for help.
- **Few steps:** make the current availability easy to understand.
- **Readable and lightweight:** clear language, large touch targets and strong contrast.
- **Privacy-conscious:** the app does not request, store or send the visitor's location to the backend. Directions use the place destination.
- **Transparent information:** show opening hours and when information was last updated once verified real data is available.

## What's implemented

- List support places through a REST API.
- Filter by service type: soup kitchens, shelters, showers and clothing.
- Show places that are open now, using Madrid local time.
- Show the next place opening and its opening time when no suitable place is currently open.
- Handle more than one opening slot per day, overnight schedules and 24-hour schedules.
- Show directions through a Google Maps destination link.
- Provide a mobile-first React interface with keyboard-accessible controls.

The application currently runs with **fictional development records only**. The production data workflow is not complete.

## Screenshots

The interface is designed around a few clear states: a service that is open now, and the next available opening when no service in the selected category is currently open.

| Open now | Next opening — shelter | Next opening — showers |
| --- | --- | --- |
| ![Open now](docs/screenshots/cerca-madrid-open-now.jpg) | ![Next opening for shelter](docs/screenshots/cerca-madrid-next-opening-shelter.jpg) | ![Next opening for showers](docs/screenshots/cerca-madrid-next-opening-showers.jpg) |

> **Prototype notice:** screenshots show fictional `TEST` records and are for interface demonstration only. They must not be used to locate real support services.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5, Spring Web, Spring Data JPA, Bean Validation |
| Database | H2 in-memory database for development; PostgreSQL or MySQL is being considered for a later stage |
| Frontend | React, Vite, CSS |
| UI and accessibility | Atkinson Hyperlegible, Lucide icons |
| Tests | JUnit 5, Spring Boot Test, MockMvc |
| Workflow | Maven, npm, Git, Trello |

## Run locally

### Requirements

- JDK 21 or newer
- Node.js and npm
- Maven (or use the included Maven Wrapper)

### 1. Start the backend

From the repository root:

```bash
mvn spring-boot:run
```

On Windows, the included wrapper can be used instead:

```bat
mvnw.cmd spring-boot:run
```

The backend starts at `http://localhost:8080`. The current `dev` profile loads six fictional test places into an in-memory H2 database. The database is recreated when the application restarts.

H2 console (development only):

- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:madridhelp`
- Username: `sa`
- Password: leave blank

### 2. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite starts at `http://localhost:5173` and forwards `/api` requests to the backend.

### 3. Run checks

Backend tests, from the repository root:

```bash
mvn test
```

Frontend lint and production build, from `frontend/`:

```bash
npm run lint
npm run build
```

## API overview

| Endpoint | Description |
| --- | --- |
| `GET /api/places` | List all places. |
| `GET /api/places?type=SOUP_KITCHEN` | Filter by type: `SOUP_KITCHEN`, `SHELTER`, `SHOWER` or `CLOTHING`. |
| `GET /api/places?openNow=true` | Return only places open now in Madrid time. |
| `GET /api/places/next-opening` | Find the place that opens next; an optional `type` filter is supported. |

The next-opening endpoint is separate from the open-now filter: a closed place is never returned as currently open.

## Important scheduling rules

- Opening hours are stored as individual schedule rows, allowing multiple time ranges on the same day.
- If the closing time is earlier than the opening time, the schedule crosses midnight and belongs to the day it starts.
- Equal opening and closing times represent a 24-hour slot (for example, `00:00 → 00:00`).
- Opening time is inclusive; closing time is exclusive.
- The application uses an injected `Clock` configured for Madrid time, which also makes time-dependent tests deterministic.

## Architecture

The current request flow and the responsibilities of the frontend, REST API, service layer, repository and development database are documented in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), including a Mermaid diagram.

## Project structure

```text
src/main/java/com/madridhelp/
  controller/   REST endpoints
  service/      business logic and opening-hours rules
  repository/   data access
  model/        JPA entities
  dto/          API response models
  config/       clock configuration and development data
src/test/       backend tests
frontend/       React application (Vite)
docs/           design decisions and rationale
```

## Design and quality notes

The design rationale — including the visual identity, typography, contrast choices, interface behaviour and accessibility checks — is documented in [docs/DESIGN.md](docs/DESIGN.md).

The recorded Lighthouse mobile audit is 100 for Accessibility, Best Practices and SEO, and 99 for Performance. These automated scores are useful checks, not proof of full WCAG conformance; testing with people who use assistive technology is still needed.

## Data sources and credits

- **Current development data:** fictional test records only.
- **Planned source for real data:** the City Council of Madrid open dataset *Centros de acogida de la Red Municipal de Atención a Personas Sin Hogar*, published under CC BY 4.0. It has not yet been integrated as a verified live directory.
- **Possible mapping data:** OpenStreetMap may be considered later; its ODbL attribution requirements would need to be respected.
- **Icons and hand-heart logo drawing:** [Lucide](https://lucide.dev), ISC licence.
- **Font:** Atkinson Hyperlegible by the Braille Institute, SIL Open Font License, distributed via Fontsource.

## Development process and AI transparency

This project was built with Claude generating the initial design decisions, application code and tests. I drove the work as Product Owner: defining the problem, prioritising the backlog, making product and design decisions, and reviewing and running the generated code and tests.

I document this collaboration transparently as part of my portfolio, including the distinction between product ownership and AI-generated implementation.

---

<p align="center"><em>Built around a simple idea: useful information should be easier to reach.</em></p>
