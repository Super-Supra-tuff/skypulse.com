# SkyPulse

A highly advanced real-time weather web application with adaptive weather-themed UI, animated backgrounds, and a comprehensive split-screen dashboard.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at `/api`)
- `pnpm --filter @workspace/weather-app run dev` — run the React frontend (port 20578, proxied at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 18 + Vite + Tailwind CSS v4 + Wouter (routing) + Recharts (charts) + Leaflet (map)
- API: Express 5
- DB: PostgreSQL + Drizzle ORM (`lib/db`) — `saved_locations` table
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec in `lib/api-spec/openapi.yaml`)
- Build: esbuild (CJS bundle for API server)
- Weather data: Open-Meteo free API (no key required), Air Quality API, Geocoding API

## Where things live

- `lib/api-spec/openapi.yaml` — source of truth for all API contracts
- `lib/api-client-react/src/generated/` — generated React Query hooks
- `lib/api-zod/src/generated/` — generated Zod schemas for server validation
- `lib/db/src/schema/locations.ts` — saved locations DB schema
- `artifacts/api-server/src/lib/weather.ts` — Open-Meteo API client (all weather functions)
- `artifacts/api-server/src/routes/` — weather, geocode, locations routes
- `artifacts/weather-app/src/` — React app
  - `contexts/WeatherContext.tsx` — global state (location, theme, units, audio)
  - `components/WeatherBackground.tsx` — animated CSS backgrounds (rain/snow/storm/fog/stars/sun)
  - `pages/Dashboard.tsx` — 25-metric split-screen dashboard
  - `pages/Forecast.tsx` — 16-day forecast + hourly Recharts
  - `pages/RadarMap.tsx` — Leaflet interactive map + layer toggles + timeline slider
  - `pages/History.tsx` — 3-week historical data with charts
  - `pages/Locations.tsx` — saved location management

## Architecture decisions

- Weather theme applied via `data-weather` attribute on `<html>`, pure CSS animations keyed to weather type
- Moon phase computed mathematically (Open-Meteo doesn't expose it as a daily variable)
- All weather data proxied through Express backend — no API keys needed (Open-Meteo is free)
- Historical data uses `archive-api.open-meteo.com` (separate endpoint from forecast)
- Units (°C/°F) stored in `localStorage` key `wx-units`; active location in `wx-location`

## Product

- **Dashboard**: Live 25-metric display (temp, feels like, H/L, humidity, pressure, wind, gusts, UV, visibility, dew point, cloud cover, precip chance/amount, sunrise, sunset, moon phase, AQI, PM2.5/10, tree/grass/weed pollen, ceiling, solar radiation, wet bulb temp) + saved location comparison cards
- **Forecast**: 16-day daily outlook with temperature range bars + 24-hour Recharts line/bar charts for temp/precipitation/wind
- **Radar Map**: Leaflet interactive map with 4 weather layer toggles (precipitation/wind/temp/cloud) + 7-day timeline slider with auto-play
- **History**: Custom date range picker + temperature/precipitation/wind charts + day-by-day grid
- **Locations**: Search (Open-Meteo geocoding), save, delete, and set active locations with PostgreSQL persistence
- **Soundscapes**: Toggle HTML5 audio ambience for applicable weather conditions
- **Adaptive themes**: 7 weather themes (clear-day, clear-night, cloudy, rain, snow, storm, fog) with unique CSS particle animations

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- `moon_phase` is NOT a valid Open-Meteo daily variable — compute it mathematically with `calculateMoonPhase()`
- `relative_humidity_2m_max` is not valid for daily forecast — use hourly data or omit
- Run `pnpm run typecheck:libs` before typechecking leaf packages to rebuild composite lib declarations
- Always restart the API server workflow after changing `artifacts/api-server/src/`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
