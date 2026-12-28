# Cerca Madrid — Frontend

This directory contains the React + Vite frontend for Cerca Madrid.

For the project purpose, prototype limitations, full-stack setup, API endpoints and design rationale, see the [root README](../README.md).

## Run locally

Start the Spring Boot backend from the repository root first. Then, from this directory:

```bash
npm install
npm run dev
```

Open the Vite development URL shown in the terminal (normally `http://localhost:5173`). The Vite configuration proxies `/api` requests to the backend at `http://localhost:8080`.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server. |
| `npm run lint` | Run ESLint. |
| `npm run build` | Create the production build in `dist/`. |
| `npm run preview` | Preview the production build locally. |

> **Prototype warning:** the backend currently supplies fictional development records. Do not use the application to find real support services.
