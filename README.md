# Downgrooves.Angular

The front end for [Downgrooves.com](https://downgrooves.com), my personal music project website. As a DJ and music producer for over 25 years, I have amassed an extensive collection of original music, remixes, DJ sets and YouTube performance videos. This site collects all of those into a single place.

It is a single-page application built with **Angular 20**. Most of its data comes from a .NET WebAPI, which lives in a separate repository: [Downgrooves.Core5](https://github.com/djericj/Downgrooves.Core5).

## Features

- **Releases and remixes**: browse original releases, remixes and other music, each with a detail page and track list
- **Mixes**: DJ sets grouped by category, with track listings
- **Built-in audio player**: stream release tracks and mixes in the browser, without leaving the page you're on
- **Modular**: a page for modular synth performance videos
- **Shop and contact** pages
- Masonry/Isotope tile layouts, Bootstrap 5 styling and Font Awesome icons

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Angular 20 (NgModule-based), RxJS, TypeScript 5.8 |
| UI | Bootstrap 5, Font Awesome 6, ngx-masonry, Isotope |
| Utilities | lodash, moment |
| Testing | Karma + Jasmine |
| CI | Azure DevOps (`azure-pipelines.yml`) |

## Getting started

### Prerequisites

- Node.js 22.x (the version the CI pipeline uses)
- A running instance of the [Downgrooves WebAPI](https://github.com/djericj/Downgrooves.Core5), which by default is expected at `http://localhost:5000/`

### Install and run

```bash
npm install
npm start
```

Then open http://localhost:4200. The dev server rebuilds and reloads when you change a file.

### Configuration

The app loads its settings at startup from `src/assets/config.json`, before any other HTTP request is made:

```json
{
  "apiUrl": "http://localhost:5000/",
  "token": "<api bearer token>"
}
```

| Key | Purpose |
| --- | --- |
| `apiUrl` | Base URL of the WebAPI. Include the trailing slash, because endpoint paths are appended to it directly (`releases`, `mixes`, `videos`, …). |
| `token` | Bearer token that `AuthInterceptor` adds to every API request. |

Because the file is fetched at runtime rather than compiled in, you can point a built copy at a different API by editing `assets/config.json` in the deployed output. You don't need to rebuild.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Serve the app locally with the development configuration |
| `npm run build` | Production build, written to `dist/downgrooves.angular` |
| `npm run watch` | Development build that rebuilds when files change |
| `npm test` | Run the unit tests with Karma in Chrome |

## Routes

The app uses hash-based routing (`/#/...`), so it can be served from any static host without server-side rewrite rules.

| Path | Page |
| --- | --- |
| `/` | Home |
| `/releases`, `/release/:collectionId/:name` | Original releases |
| `/remixes`, `/remix/:collectionId/:name` | Remixes |
| `/other-music`, `/other-music/:collectionId/:name` | Other music |
| `/mixes`, `/mix/:mixId/:name` | DJ mixes |
| `/modular` | Modular videos |
| `/shop` | Shop |
| `/contact` | Contact |

Any unknown path redirects to `/not-found`.

## Project structure

```
src/
├── app/
│   ├── components/   # Routed pages (home, releases, mixes, player, …)
│   ├── widgets/      # Reusable UI pieces (header, tiles, tracklist, slider, buttons)
│   ├── services/     # API access (releases, mixes, videos, artists), audio player, config
│   ├── models/       # TypeScript interfaces for API data
│   ├── pipes/        # Formatting helpers (time, release date, URLs, ordering)
│   └── auth.interceptor.ts
├── assets/           # config.json and images
└── environments/     # Build-time environment flags
```

## Build and deployment

This site and its companion projects (Downgrooves.Core5, Downgrooves.Mobile) are built and released through Azure DevOps. On every push to `main`, the pipeline installs dependencies, runs `ng build`, zips the `dist` folder and publishes it as a build artifact. Release pipelines then deploy that artifact to a local development server and to an AWS-hosted production environment. Both environments run on Linux hosts, which keeps hosting fast and cheap.
