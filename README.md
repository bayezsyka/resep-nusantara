# Resep Nusantara

A React frontend for browsing Indonesian food and drink recipes. The interface includes search and filters, ingredient lists, preparation steps, favorites, reviews, and forms for creating and editing recipes. The project uses Vite with a progressive web app plugin.

## Run locally

Install dependencies with `npm ci`. For local development, set `VITE_API_BASE_URL` in `.env.local` to point to a compatible recipe backend, then run `npm run dev`. This repository contains the frontend only; recipe data and server-backed actions require the API.

On case-sensitive file systems, the current source has imports that use `utils` instead of `Utils`. Match those imports to [`src/Utils/`](src/Utils/) in your local checkout before running the app. Run `npm run build` for a production bundle, then `npm run preview` to serve it locally.
