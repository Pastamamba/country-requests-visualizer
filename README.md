# Country Requests Visualizer

An interactive world map that shows request volume by country. Built with React, TypeScript, D3 and react-simple-maps.

- Hover a country to see its request count
- Color scale by volume, with zoom, pan and country search

The map reads its data from JSON files in `public/`. `country_requests_data.json` holds the request count for each country.

## Run locally

```bash
pnpm install
pnpm dev
```

Then open http://localhost:5173.

## Build

```bash
pnpm build
pnpm preview
```
