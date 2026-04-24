# Floorplan Georeferencer & Walk Route Planner

A browser-based tool for georeferencing building floorplans onto a web map, drawing walk routes, and exporting/syncing the results.

## Features

- **Georeference floorplans** by clicking 4 control points on the floorplan and 4 matching points on the map (with perpendicular snapping for clean rectangles)
- **Auto-georeference** from world files (`.pgw`, `.pnw`, `.jgw`, `.tfw`), `.aux.xml` files, or GeoTIFF (`.tif`)
- **Floorplan zoom & pan** in the side panel (scroll to zoom, click-drag to pan)
- **Draw walk routes** with 4 segment types: Indoor Trunk, Outdoor, Branch, Link
- **Place QR code markers** and **room markers** with automatic labeling
- **Real-time length stats** in feet, per type and global total
- **Multiple basemaps**: Carto Light/Dark, OpenStreetMap, Esri Satellite
- **Place search** via OpenStreetMap Nominatim
- **PDF export** of the map view with legend, stats, and coordinate bounds
- **Sync to ArcGIS Online** via OAuth login (creates a hosted feature service with route segments, QR codes, and room markers)
- **Step-by-step workflow** with guided popups

## Usage

1. Serve the directory with a local web server (required — `file://` protocol won't work due to CORS):
   ```bash
   python -m http.server 8000
   ```
   or
   ```bash
   npx serve .
   ```
2. Open `http://localhost:8000` in your browser.
3. Click **Load Image** to pick a floorplan from your computer (or use the included `floorplan.png`).
4. Follow the workflow steps in the toolbar.

## ArcGIS Online sync setup

To use the **Sync AGOL** feature, you need a registered application in your AGOL org:

1. Go to **AGOL > Content > New Item > Application > Other application**
2. Register the app and add `http://localhost:8000/oauth-callback.html` as a redirect URI
3. Copy the **Client ID** into the sync modal
4. Click **Log in with ArcGIS** and sign in with your normal AGOL credentials

## Tech

- [MapLibre GL JS](https://maplibre.org/) for the web map
- [jsPDF](https://github.com/parallax/jsPDF) for PDF export
- [geotiff.js](https://github.com/geotiffjs/geotiff.js) for reading GeoTIFF metadata
- OpenStreetMap Nominatim for place search
- ArcGIS REST API for AGOL sync

No build step, no npm install — just plain HTML/JS with CDN dependencies.
"# floorplan-walk-route-planner" 
