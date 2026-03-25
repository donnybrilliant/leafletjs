---
name: leafletjs
description: "Comprehensive Leaflet.js mapping skill covering map creation, tile layers, markers, GeoJSON, choropleth maps, custom controls, performance optimization, plugins, and framework integration. Use this skill whenever the user wants to create interactive maps, add markers or popups, work with GeoJSON data, build choropleth/heatmap visualizations, optimize map performance for large datasets, integrate Leaflet with React/Vue/Angular/Svelte, handle offline maps, customize tile layers, or do anything involving Leaflet.js or react-leaflet. Also trigger when the user mentions interactive maps, map markers, tile layers, geographic visualization, coordinate systems, map panes, or map-based UI — even if they don't explicitly say 'Leaflet'."
---

# Leaflet.js Skill

Leaflet is the leading open-source JavaScript library for interactive maps. Current stable version is **1.9.4**. Version 2.0 is in alpha (ESM modules, ES6 classes, pointer events).

This skill covers everything needed to build production-quality interactive maps — from basic setup through advanced performance optimization. Reference files in `references/` contain deep-dive material; read them when you need specifics.

## Reference Files

- `references/api-reference.md` — Complete API: Map, TileLayer, Marker, Popup, Tooltip, Path, GeoJSON, Controls, Events, Utilities, CRS. **Read when** you need exact constructor signatures, option defaults, or method lists.
- `references/plugins-and-extensions.md` — Essential plugins (clustering, drawing, heatmaps, vector tiles, offline caching), extending Leaflet classes, custom layers/controls. **Read when** the task involves plugins or extending Leaflet.
- `references/framework-integration.md` — React (react-leaflet), Vue, Angular, Svelte, Next.js/SSR, TypeScript setup. **Read when** integrating Leaflet into a framework.
- `references/performance.md` — Canvas/WebGL rendering, marker clustering strategies, viewport-based loading, memory management, large dataset handling. **Read when** dealing with 1000+ features or performance issues.

---

## Setup

### npm (recommended for bundled projects)
```bash
npm install leaflet
npm install -D @types/leaflet  # TypeScript
```

Import both CSS and JS:
```typescript
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';
```

### CDN
```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
  integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"
  integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
```

### Critical requirement
The map container **must have a defined height** before initialization:
```css
#map { height: 400px; }
/* Or for fullscreen: */
html, body, #map { height: 100%; margin: 0; padding: 0; }
```

---

## Core Patterns

### Basic Map
```javascript
const map = L.map('map').setView([51.505, -0.09], 13);

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
  attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'
}).addTo(map);
```

Always include attribution — it is legally required for OpenStreetMap tiles and good practice for all providers.

### Markers and Popups
```javascript
// Simple marker with popup
L.marker([51.5, -0.09])
  .addTo(map)
  .bindPopup('<b>Hello</b><br>I am a popup.')
  .openPopup();

// Circle (radius in meters)
L.circle([51.508, -0.11], {
  color: 'red', fillColor: '#f03', fillOpacity: 0.5, radius: 500
}).addTo(map);

// Polygon
L.polygon([
  [51.509, -0.08], [51.503, -0.06], [51.51, -0.047]
]).addTo(map);

// Standalone popup (auto-closes previous)
L.popup()
  .setLatLng([51.513, -0.09])
  .setContent('Standalone popup')
  .openOn(map);  // Use openOn, not addTo
```

### Custom Icons
```javascript
// Reusable icon class
const CustomIcon = L.Icon.extend({
  options: {
    iconSize: [38, 95],
    iconAnchor: [22, 94],
    popupAnchor: [-3, -76],
    shadowUrl: 'shadow.png',
    shadowSize: [50, 64],
    shadowAnchor: [4, 62]
  }
});

const greenIcon = new CustomIcon({ iconUrl: 'green.png' });
L.marker([51.5, -0.09], { icon: greenIcon }).addTo(map);

// HTML-based icon (no image needed)
const divIcon = L.divIcon({
  className: 'custom-div-icon',
  html: '<div style="background:red;width:20px;height:20px;border-radius:50%"></div>',
  iconSize: [20, 20],
  iconAnchor: [10, 10]
});
```

### Map Events
```javascript
// Click handler
map.on('click', (e) => {
  L.popup()
    .setLatLng(e.latlng)
    .setContent('Clicked at ' + e.latlng.toString())
    .openOn(map);
});

// Geolocation
map.locate({ setView: true, maxZoom: 16 });
map.on('locationfound', (e) => {
  L.marker(e.latlng).addTo(map).bindPopup('Within ' + e.accuracy + 'm').openPopup();
  L.circle(e.latlng, e.accuracy).addTo(map);
});
map.on('locationerror', (e) => console.error(e.message));
```

---

## GeoJSON

GeoJSON is Leaflet's primary format for geographic features. The `L.geoJSON` layer handles Points, LineStrings, Polygons, and all Multi* variants.

```javascript
// Basic usage
L.geoJSON(geojsonData).addTo(map);

// Full-featured pattern
const geojsonLayer = L.geoJSON(data, {
  // Style polygons/lines by feature properties
  style: (feature) => ({
    fillColor: getColor(feature.properties.value),
    weight: 2,
    opacity: 1,
    color: 'white',
    fillOpacity: 0.7
  }),

  // Convert points to custom markers
  pointToLayer: (feature, latlng) => {
    return L.circleMarker(latlng, {
      radius: 8, fillColor: '#ff7800', color: '#000',
      weight: 1, opacity: 1, fillOpacity: 0.8
    });
  },

  // Bind interactions to each feature
  onEachFeature: (feature, layer) => {
    layer.bindPopup(feature.properties.name);
    layer.on({
      mouseover: highlightFeature,
      mouseout: resetHighlight,
      click: zoomToFeature
    });
  },

  // Filter features
  filter: (feature) => feature.properties.show !== false
}).addTo(map);
```

### Deferred data loading
```javascript
const layer = L.geoJSON().addTo(map);
// Later...
layer.addData(newFeatureCollection);
```

---

## Choropleth Maps

The classic data visualization pattern — color regions by data values.

```javascript
// Color scale (ColorBrewer-inspired)
function getColor(d) {
  return d > 1000 ? '#800026' :
         d > 500  ? '#BD0026' :
         d > 200  ? '#E31A1C' :
         d > 100  ? '#FC4E2A' :
         d > 50   ? '#FD8D3C' :
         d > 20   ? '#FEB24C' :
         d > 10   ? '#FED976' : '#FFEDA0';
}

// Interactive highlighting
function highlightFeature(e) {
  const layer = e.target;
  layer.setStyle({ weight: 5, color: '#666', dashArray: '', fillOpacity: 0.7 });
  layer.bringToFront();
  info.update(layer.feature.properties);
}

function resetHighlight(e) {
  geojson.resetStyle(e.target);
  info.update();
}

function zoomToFeature(e) {
  map.fitBounds(e.target.getBounds());
}
```

### Info Control
```javascript
const info = L.control();
info.onAdd = function() {
  this._div = L.DomUtil.create('div', 'info');
  this.update();
  return this._div;
};
info.update = function(props) {
  const content = props
    ? '<b>' + props.name + '</b><br>' + props.density + ' / mi<sup>2</sup>'
    : 'Hover over a state';
  this._div.textContent = '';
  const heading = document.createElement('h4');
  heading.textContent = 'Population Density';
  this._div.appendChild(heading);
  const detail = document.createElement('span');
  detail.textContent = content;
  this._div.appendChild(detail);
};
info.addTo(map);
```

### Legend Control
```javascript
const legend = L.control({ position: 'bottomright' });
legend.onAdd = function() {
  const div = L.DomUtil.create('div', 'info legend');
  const grades = [0, 10, 20, 50, 100, 200, 500, 1000];
  grades.forEach((grade, i) => {
    const swatch = document.createElement('i');
    swatch.style.background = getColor(grade + 1);
    div.appendChild(swatch);
    const label = document.createTextNode(
      ' ' + grade + (grades[i + 1] ? '\u2013' + grades[i + 1] : '+')
    );
    div.appendChild(label);
    div.appendChild(document.createElement('br'));
  });
  return div;
};
legend.addTo(map);
```

---

## Layer Control

```javascript
// Base layers (mutually exclusive, radio buttons)
const osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19 });
const satellite = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}');

// Overlay layers (checkboxes)
const cities = L.layerGroup([marker1, marker2, marker3]);
const parks = L.geoJSON(parkData);

// Initialize map with default layers
const map = L.map('map', { center: [39.73, -104.99], zoom: 10, layers: [osm, cities] });

// Add control
L.control.layers(
  { 'Street': osm, 'Satellite': satellite },
  { 'Cities': cities, 'Parks': parks }
).addTo(map);
```

Only add one base layer to the map at init — the control handles switching.

---

## Tile Providers

### Free options
| Provider | URL Pattern | Style |
|----------|------------|-------|
| OpenStreetMap | `https://tile.openstreetmap.org/{z}/{x}/{y}.png` | Standard |
| CartoDB Positron | `https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png` | Light/minimal |
| CartoDB Dark Matter | `https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png` | Dark |
| CartoDB Voyager | `https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png` | Colorful |
| Stadia Smooth Dark | `https://tiles.stadiamaps.com/tiles/alidade_smooth_dark/{z}/{x}/{y}{r}.png` | Dark |
| OpenTopoMap | `https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png` | Topographic |

### Dark mode via CSS filter (works with any tiles)
```css
@media (prefers-color-scheme: dark) {
  .leaflet-tile {
    filter: brightness(0.6) invert(1) contrast(3) hue-rotate(200deg) saturate(0.3) brightness(0.7);
  }
  .leaflet-container { background: #303030; }
}
```

---

## Map Configuration

### Constraining the view
```javascript
const map = L.map('map', {
  center: [30, 0],
  zoom: 2,
  minZoom: 2,
  maxZoom: 18,
  maxBounds: [[-90, -180], [90, 180]],
  maxBoundsViscosity: 1.0,  // Hard boundary (0 = none, 1 = can't drag past)
  worldCopyJump: true        // Seamless world wrapping
});
```

### Fractional zoom
```javascript
const map = L.map('map', {
  zoomSnap: 0.25,   // Allow quarter-zoom levels
  zoomDelta: 0.25,  // Button/keyboard zoom increment
  wheelPxPerZoomLevel: 120  // Mousewheel sensitivity
});
```

### Animated transitions
```javascript
map.flyTo([48.856, 2.352], 14);               // Smooth pan + zoom
map.fitBounds(layer.getBounds(), { padding: [50, 50] });  // Fit with padding
```

### Map panes (z-ordering)
```javascript
// Create a pane for labels above other layers, with click-through
map.createPane('labels');
map.getPane('labels').style.zIndex = 650;
map.getPane('labels').style.pointerEvents = 'none';

L.tileLayer('https://{s}.basemaps.cartocdn.com/light_only_labels/{z}/{x}/{y}.png', {
  pane: 'labels'
}).addTo(map);
```

---

## Mobile

### Required viewport meta
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
```

### Fullscreen CSS
```css
body { padding: 0; margin: 0; }
html, body, #map { height: 100%; width: 100vw; }
```

Use `height: 100%` (not `100vh`) — `vh` has issues on mobile Chrome where the address bar affects the viewport height.

---

## Accessibility

- Set `alt` on every marker: `L.marker(latlng, { alt: 'City Hall' })`
- Keyboard navigation works by default (arrows to pan, +/- to zoom)
- For DivIcons, include accessible labels in the HTML for screen readers
- Decorative maps should use the `inert` attribute on the container
- Controls should appear before markers in DOM order (affects focus order)
- Test with keyboard-only navigation and screen readers

---

## Common Pitfalls

### Gray/missing tiles
The container has no height, or you resized a hidden container. Call `map.invalidateSize()` after making it visible.

### Default marker icons broken in bundlers
Webpack/Vite cannot resolve the default marker image paths. Fix:
```javascript
import icon from 'leaflet/dist/images/marker-icon.png';
import iconShadow from 'leaflet/dist/images/marker-shadow.png';
import iconRetina from 'leaflet/dist/images/marker-icon-2x.png';

L.Marker.prototype.options.icon = L.icon({
  iconUrl: icon,
  iconRetinaUrl: iconRetina,
  shadowUrl: iconShadow,
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41]
});
```

### Memory leaks
- Always call `map.remove()` when destroying the map
- Remove event listeners with `map.off()` or `L.DomEvent.off()`
- Use `layerGroup.clearLayers()` before re-adding data
- In React, clean up in the `useEffect` return function

### CRS.Simple coordinate order
Coordinates are `[y, x]` not `[x, y]` — Leaflet uses `[lat, lng]` convention everywhere:
```javascript
const yx = (x, y) => L.latLng(y, x);  // Helper for intuitive x,y usage
```

### Leaflet + SSR
Leaflet accesses `window` and `document` on import. In Next.js:
```javascript
const Map = dynamic(() => import('./MapComponent'), { ssr: false });
```

---

## Non-Geographical Maps (CRS.Simple)

For floor plans, game maps, or image overlays:
```javascript
const map = L.map('map', { crs: L.CRS.Simple, minZoom: -5 });
const bounds = [[0, 0], [1000, 1000]];
L.imageOverlay('floorplan.png', bounds).addTo(map);
map.fitBounds(bounds);
```

---

## Quick Decision Guide

| Need | Solution |
|------|----------|
| < 100 markers | Plain `L.marker` |
| 100-10k markers | `L.markerCluster` plugin |
| 10k-100k markers | Canvas renderer + `L.circleMarker` |
| 100k+ points | Supercluster or WebGL (Leaflet.glify) |
| Colored regions | GeoJSON + `style` function (choropleth) |
| Heatmap | Leaflet.heat plugin |
| Drawing tools | Leaflet-Geoman or Leaflet.draw |
| Offline maps | PouchDB tile caching or pre-downloaded tiles |
| React integration | react-leaflet (read `references/framework-integration.md`) |
| Dark theme | CartoDB Dark Matter tiles or CSS filter |
