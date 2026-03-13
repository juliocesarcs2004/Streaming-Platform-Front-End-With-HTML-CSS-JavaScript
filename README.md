# ScreenMatch Front-End

ScreenMatch is a small streaming-style front-end built with plain HTML, CSS, and JavaScript. The application displays TV series data retrieved from a backend running on `http://localhost:8080`, highlights featured collections on the home page, lets users filter titles by category, and provides a dedicated details page with seasons and episodes for a selected series.

This repository contains only the client-side implementation. There is no build step, package manager configuration, or front-end framework involved. The project is organized as a static website that consumes a REST API.

## Overview

The application is composed of two main views:

- `index.html`: the home page, which loads featured lists such as latest releases, top titles, and a general list of series.
- the details page (`details.html` in the source code), which shows the poster, rating, synopsis, cast, available seasons, and episode listings for a selected series.

The UI follows a streaming platform visual style, including:

- a branded header with logo and category selector
- horizontal/grid-based poster lists
- gradient backgrounds
- a separate details layout focused on series metadata and season browsing

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript with ES modules
- Fetch API for HTTP requests
- Google Fonts (`Inter`)
- Google Material Symbols

## How the Application Works

### Home Page

When `index.html` loads, the script at `scripts/index.js` makes three parallel API requests:

- `/series/top5`
- `/series/releases`
- `/series`

The returned data is used to render poster cards inside the corresponding sections:

- Latest releases on ScreenMatch
- Popular titles on ScreenMatch
- Titles on ScreenMatch

Each poster links to the details page using the selected series ID:

```text
details page URL in source: /detalhes.html?id=<series-id>
```

### Category Filter

The category selector in the header allows the user to filter content by genre. When a category other than the all-items option (`all` in the source code) is selected, the main home sections are hidden and a dedicated category section is shown. The front-end then requests:

```text
/series/categoria/<category>
```

The response is rendered as a new list of posters.

Available category options currently hard-coded in the interface:

- `comedy`
- `action`
- `crime`
- `drama`
- `adventure`

### Series Details Page

The details page reads the `id` query parameter from the URL and makes separate API calls to populate the screen:

- `/series/{id}` to load general series information
- the all-seasons endpoint (`/series/{id}/seasons/all` in the source code) to populate the season selector
- the season episodes endpoint (`/series/{id}/seasons/{season}` in the source code) when the user selects a specific season or all seasons

The page displays:

- poster image
- title
- average rating
- synopsis
- starring actors
- season selector
- episode list grouped by season

## API Integration

All requests are centralized in `scripts/getDados.js`, which defines the API base URL:

```javascript
const baseURL = 'http://localhost:8080';
```

Because of that, the application expects a backend server to be running locally on port `8080`.

### Expected Endpoints

Based on the current front-end implementation, the backend should provide at least these routes:

- `GET /series`
- `GET /series/top5`
- `GET /series/releases` for latest releases
- `GET /series/category/{category}` for category filtering
- `GET /series/{id}`
- `GET /series/{id}/seasons/all` for all seasons
- `GET /series/{id}/seasons/{season}`

### Expected Data Shape

From the way the UI renders the responses, a series object is expected to contain fields such as:

- `id`
- `title`
- `poster`
- `rating`
- `synopsis`
- `actors`

Season and episode responses are expected to include fields such as:

- `season` (season)
- `episode number` (episode number)
- `title` (title)

## Project Structure

```text
.
├── index.html
├── details.html
├── styles.css
├── css/
│ ├── home.css
│ └── details.css
├── img/
│ └── logo.png
├── scripts/
│ ├── getDados.js
│ ├── index.js
│ └── series.js
└── test.js
```

### File Responsibilities

- `index.html`: home page markup
- `details.html`: details page markup
- `styles.css`: shared global styles
- `css/home.css`: home page layout and responsive rules
- `css/detalhes.css`: details page layout and responsive rules
- `scripts/getDados.js`: reusable API data-fetching helper
- `scripts/index.js`: logic for loading homepage sections and category filtering
- `scripts/series.js`: logic for the series details page
- `teste.js`: an alternative or experimental version of the homepage script

## Running the Project

Since this is a static front-end, there is no installation or build process required for the UI itself.

### Prerequisites

- a backend API available at `http://localhost:8080`
- a local static server to serve the HTML files

### Option 1: Open Directly in the Browser

You can open `index.html` directly in a browser, but depending on browser security rules and your backend configuration, using a local server is safer and more reliable.

### Option 2: Run a Local Static Server

If you have Python installed, you can serve the project locally from the repository root:

```bash
python3 -m http.server 5500
```

Then open:

```text
http://localhost:5500
```

Make sure the backend API is already running on:

```text
http://localhost:8080
```

## User Flow

1. The user opens the home page.
2. The application fetches featured series lists from the backend.
3. The user can browse posters or filter the catalog by category.
4. Clicking a poster opens the details page with the selected series ID.
5. The details page fetches series information and available seasons.
6. The user selects a season to view its episodes.

## Current Characteristics and Limitations

- The project is written with static HTML and JavaScript, so there is no routing system beyond separate HTML pages.
- Many labels, route segments, and data field names in the source code are still written in Portuguese, even though their behavior is documented here in English.
- Error handling is minimal and mostly logs messages to the browser console.
- The details page link uses an absolute path (`/details.html?id=...` in the source code), which works well when the site is served from the domain root but may require adjustment if deployed under a subdirectory.
- The category options are hard-coded in the HTML rather than loaded dynamically from the API.
- `test.js` appears to be a non-production or experimental script and is not the file currently loaded by `index.html`.

## Possible Improvements

- Improve visual feedback for loading and error states
- Make the API base URL configurable by environment
- Replace hard-coded categories with backend-driven data
- Add search functionality to match the search icon shown in the header
- Improve accessibility for keyboard navigation and screen readers
- Support deployment under nested paths by using relative links
- Add automated tests for rendering and API integration behavior

## Summary

This project is a lightweight streaming catalog interface that demonstrates how to build a front-end with no framework while still consuming a REST API and organizing data across multiple pages. It is a good fit for learning DOM manipulation, modular JavaScript, asynchronous requests, and basic responsive layout techniques.
