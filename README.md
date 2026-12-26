# SnowLine — Northeast Ikon

Source export of the site published December 25, 2026.
This is a standalone HTML, CSS and JavaScript project, with no build or install step.

## Run locally

1. Extract this ZIP.
2. Open a terminal in the extracted SnowLine folder.
3. Run:
   ```sh
   python3 -m http.server 8000 --directory dist
   ```
4. Open http://localhost:8000/ in a browser.

Alternatively, serve the contents of dist/ using any static web hosting service.
The weather feature requires internet access to the Open-Meteo forecast API.
Favorites, selected pass, and ski days used are stored in the browser's local storage.

## Source files

- dist/index.html — navigation and page layout
- dist/style.css — styling and responsive layout
- dist/app.js — resort directory, filters, weather forecasts, Weekend Planner and pass tracker
- dist/reports.js — resort-reported base depth, snowfall, operations, sources and report dates

Resort-reported values in reports.js are dated snapshots; they do not update automatically.
The weather model refreshes on page load and when Refresh weather is clicked.
No private authentication tokens, Git metadata, account data, or existing Sites hosting identifiers are included.
The suggested scheduled resort-report updates are not implemented in this exported version.
