# Leaflet Plugins and Extensions

## Table of Contents
1. [Essential Plugins](#essential-plugins)
2. [Marker Clustering](#marker-clustering)
3. [Drawing and Editing](#drawing-and-editing)
4. [Heatmaps](#heatmaps)
5. [Vector Tiles](#vector-tiles)
6. [Offline and Caching](#offline-and-caching)
7. [UI and Interaction Plugins](#ui-and-interaction-plugins)
8. [Data Loading](#data-loading)
9. [Tile Providers](#tile-providers)
10. [Extending Leaflet Classes](#extending-leaflet-classes)
11. [Custom Layers](#custom-layers)
12. [Custom Controls](#custom-controls)

---

## Essential Plugins

| Plugin | npm Package | Purpose |
|--------|-------------|---------|
| Leaflet.markercluster | `leaflet.markercluster` | Marker clustering with animation |
| Supercluster | `supercluster` | High-performance point clustering |
| Leaflet-Geoman | `@geoman-io/leaflet-geoman-free` | Drawing and geometry editing |
| Leaflet.heat | `leaflet.heat` | Canvas-based heatmaps |
| Leaflet.VectorGrid | `leaflet.vectorgrid` | Vector tile rendering |
| leaflet-providers | `leaflet-providers` | Pre-configured tile providers |
| Leaflet.fullscreen | `leaflet.fullscreen` | Fullscreen toggle control |

---

## Marker Clustering

### Leaflet.markercluster
The standard clustering plugin. Handles up to ~100k markers.

```bash
npm install leaflet.markercluster
```

```javascript
import 'leaflet.markercluster';
import 'leaflet.markercluster/dist/MarkerCluster.css';
import 'leaflet.markercluster/dist/MarkerCluster.Default.css';

const markers = L.markerClusterGroup({
  chunkedLoading: true,           // Progressive loading for large sets
  maxClusterRadius: 80,           // Cluster radius in pixels
  spiderfyOnMaxZoom: true,        // Spiderfy at max zoom
  showCoverageOnHover: true,      // Show cluster bounds
  zoomToBoundsOnClick: true,      // Zoom on cluster click
  disableClusteringAtZoom: 18,    // Stop clustering at this zoom

  // Custom cluster icon
  iconCreateFunction: function(cluster) {
    const count = cluster.getChildCount();
    let size = 'small';
    if (count > 100) size = 'large';
    else if (count > 10) size = 'medium';

    return L.divIcon({
      html: '<div><span>' + count + '</span></div>',
      className: 'marker-cluster marker-cluster-' + size,
      iconSize: L.point(40, 40)
    });
  }
});

// Bulk add (much faster than individual addLayer)
const markerArray = data.map(d => L.marker([d.lat, d.lng]).bindPopup(d.name));
markers.addLayers(markerArray);
map.addLayer(markers);

// Bulk update pattern
markers.clearLayers();
markers.addLayers(newMarkerArray);
```

### Supercluster
For datasets beyond 100k points. Client-side, runs in a Web Worker.

```bash
npm install supercluster
```

```javascript
import Supercluster from 'supercluster';

const index = new Supercluster({
  radius: 40,      // Cluster radius in pixels
  maxZoom: 16,      // Max zoom to cluster at
  minPoints: 2,     // Min points to form cluster
  extent: 256,      // Tile extent (default 512 for Mapbox)
  nodeSize: 64,     // KD-tree node size (performance tuning)
});

// Load points (GeoJSON Features with Point geometry)
index.load(points);

// Get clusters for current view
const clusters = index.getClusters(
  [west, south, east, north],  // bbox
  Math.floor(map.getZoom())     // zoom
);

// Render clusters
clusters.forEach(cluster => {
  const [lng, lat] = cluster.geometry.coordinates;
  if (cluster.properties.cluster) {
    const count = cluster.properties.point_count;
    // Render cluster marker
    L.marker([lat, lng], {
      icon: L.divIcon({
        html: '<div class="cluster">' + count + '</div>',
        iconSize: [40, 40]
      })
    }).addTo(map);
  } else {
    // Render individual point
    L.marker([lat, lng]).addTo(map);
  }
});

// Update on map move
map.on('moveend', updateClusters);
```

### PruneCluster
Fast real-time clustering. Good for live GPS tracking.

```bash
npm install prunecluster
```

```javascript
import PruneClusterForLeaflet from 'prunecluster/PruneClusterForLeaflet';

const pruneCluster = new PruneClusterForLeaflet();

// Add markers
const marker = new PruneCluster.Marker(lat, lng);
marker.data.popup = 'Hello';
pruneCluster.RegisterMarker(marker);

// Update position (live tracking)
marker.Move(newLat, newLng);
pruneCluster.ProcessView();

map.addLayer(pruneCluster);
```

---

## Drawing and Editing

### Leaflet-Geoman (recommended)
Most feature-rich. Supports draw, edit, drag, cut, rotate, split, scale, measure, and snap.

```bash
npm install @geoman-io/leaflet-geoman-free
```

```javascript
import '@geoman-io/leaflet-geoman-free';
import '@geoman-io/leaflet-geoman-free/dist/leaflet-geoman.css';

// Add toolbar
map.pm.addControls({
  position: 'topleft',
  drawCircle: true,
  drawMarker: true,
  drawPolygon: true,
  drawPolyline: true,
  drawRectangle: true,
  editMode: true,
  dragMode: true,
  cutPolygon: true,
  removalMode: true,
  rotateMode: true,
});

// Snapping
map.pm.setGlobalOptions({ snappable: true, snapDistance: 20 });

// Events
map.on('pm:create', (e) => {
  console.log(e.shape, e.layer.toGeoJSON());
});
map.on('pm:edit', (e) => console.log('Edited'));
map.on('pm:remove', (e) => console.log('Removed'));

// Get all drawn layers
const layers = map.pm.getGeomanLayers();
```

### Leaflet.draw (legacy)
```bash
npm install leaflet-draw
```

```javascript
import 'leaflet-draw';
import 'leaflet-draw/dist/leaflet.draw.css';

const drawnItems = new L.FeatureGroup();
map.addLayer(drawnItems);

const drawControl = new L.Control.Draw({
  edit: { featureGroup: drawnItems },
  draw: {
    polygon: true,
    polyline: true,
    rectangle: true,
    circle: true,
    marker: true,
    circlemarker: false
  }
});
map.addControl(drawControl);

map.on(L.Draw.Event.CREATED, (e) => {
  drawnItems.addLayer(e.layer);
});
```

---

## Heatmaps

### Leaflet.heat
Canvas-based, lightweight heatmap.

```bash
npm install leaflet.heat
```

```javascript
import 'leaflet.heat';

// Data format: [lat, lng, intensity]
const heatData = [
  [51.5, -0.09, 0.5],
  [51.51, -0.1, 0.8],
  [51.49, -0.08, 1.0],
  // ...
];

L.heatLayer(heatData, {
  radius: 25,        // Blur radius in pixels
  blur: 15,          // Blur amount
  maxZoom: 17,       // Max zoom for clustering
  max: 1.0,          // Max intensity value
  minOpacity: 0.05,  // Min opacity
  gradient: {        // Custom color gradient
    0.4: 'blue',
    0.6: 'cyan',
    0.7: 'lime',
    0.8: 'yellow',
    1.0: 'red'
  }
}).addTo(map);
```

### Dynamic updates
```javascript
const heat = L.heatLayer([], { radius: 25 }).addTo(map);

// Add points
heat.addLatLng([51.5, -0.09]);

// Replace all data
heat.setLatLngs(newData);

// Update options
heat.setOptions({ radius: 30 });

// Redraw
heat.redraw();
```

---

## Vector Tiles

### Leaflet.VectorGrid
Render vector tiles from GeoJSON/TopoJSON or Mapbox Vector Tile (MVT) sources.

```bash
npm install leaflet.vectorgrid
```

```javascript
import 'leaflet.vectorgrid';

// From Mapbox Vector Tiles (MVT/PBF)
L.vectorGrid.protobuf('https://tiles.example.com/{z}/{x}/{y}.pbf', {
  vectorTileLayerStyles: {
    water: { fillColor: '#9bc2c4', fillOpacity: 1, fill: true, stroke: false },
    roads: { color: '#888', weight: 1 },
    buildings: { fillColor: '#ddd', fillOpacity: 0.8, fill: true }
  },
  maxZoom: 14,
  interactive: true
}).addTo(map);

// From GeoJSON (sliced client-side)
L.vectorGrid.slicer(geojsonData, {
  rendererFactory: L.canvas.tile,
  vectorTileLayerStyles: {
    sliced: { fillColor: '#ff0', fillOpacity: 0.5 }
  }
}).addTo(map);
```

---

## Offline and Caching

### PouchDB Tile Caching
Transparent tile caching using PouchDB (IndexedDB under the hood).

```bash
npm install leaflet.tilelayer.pouchdbcached pouchdb-browser
```

```javascript
import 'leaflet.tilelayer.pouchdbcached';

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  useCache: true,              // Enable caching
  saveToCache: true,           // Save new tiles to cache
  cacheMaxAge: 24 * 3600 * 1000,  // Cache TTL (24 hours)
  useOnlyCache: false,         // true = offline only
  crossOrigin: true            // Required for caching
}).addTo(map);
```

### Pre-downloaded Tiles
Serve tiles from local files matching `{z}/{x}/{y}.png` structure:
```javascript
L.tileLayer('file:///path/to/tiles/{z}/{x}/{y}.png', {
  maxZoom: 12,
  tms: false
}).addTo(map);
```

Tools for downloading: `tiledownload`, `mbtiles-server`, custom scripts using tile math.

---

## UI and Interaction Plugins

### leaflet-providers
Pre-configured tile providers:
```javascript
import 'leaflet-providers';
L.tileLayer.provider('CartoDB.Positron').addTo(map);
L.tileLayer.provider('Stadia.AlidadeSmoothDark').addTo(map);
L.tileLayer.provider('Esri.WorldImagery').addTo(map);
```

### Leaflet.fullscreen
```javascript
import 'leaflet.fullscreen';
L.control.fullscreen({ position: 'topleft' }).addTo(map);
map.on('fullscreenchange', () => console.log(map.isFullscreen()));
```

### Leaflet.MiniMap
Overview minimap:
```javascript
import 'leaflet-minimap';
const osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png');
new L.Control.MiniMap(osm, { toggleDisplay: true }).addTo(map);
```

### Leaflet Search
Search markers by property:
```javascript
import 'leaflet-search';
map.addControl(new L.Control.Search({
  layer: markersLayer,
  propertyName: 'name',
  marker: false,
  moveToLocation: (latlng, title, map) => map.setView(latlng, 15)
}));
```

### Leaflet.TimeDimension
Time-based playback:
```javascript
import 'leaflet-timedimension';
const map = L.map('map', {
  timeDimension: true,
  timeDimensionControl: true,
  timeDimensionControlOptions: { timeSliderDragUpdate: true }
});
```

---

## Data Loading

### leaflet-omnivore
Load CSV, KML, GPX, TopoJSON, WKT:
```javascript
import omnivore from 'leaflet-omnivore';

omnivore.csv('data.csv').addTo(map);
omnivore.kml('data.kml').addTo(map);
omnivore.gpx('track.gpx').addTo(map);
omnivore.topojson('data.topojson').addTo(map);
omnivore.wkt('data.wkt').addTo(map);

// With custom parsing
omnivore.csv('data.csv', null, L.geoJSON(null, {
  pointToLayer: (feature, latlng) => L.circleMarker(latlng)
})).addTo(map);
```

---

## Tile Providers

### Using leaflet-providers
Install `leaflet-providers` for simple access to dozens of providers.

### Common free providers
```javascript
// OpenStreetMap (default, no key needed)
L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png')

// CartoDB styles
L.tileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png')       // Positron
L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png')        // Dark Matter
L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png')  // Voyager
L.tileLayer('https://{s}.basemaps.cartocdn.com/light_only_labels/{z}/{x}/{y}{r}.png')    // Labels only

// Stadia Maps
L.tileLayer('https://tiles.stadiamaps.com/tiles/alidade_smooth/{z}/{x}/{y}{r}.png')
L.tileLayer('https://tiles.stadiamaps.com/tiles/alidade_smooth_dark/{z}/{x}/{y}{r}.png')
L.tileLayer('https://tiles.stadiamaps.com/tiles/stamen_toner/{z}/{x}/{y}{r}.png')
L.tileLayer('https://tiles.stadiamaps.com/tiles/stamen_watercolor/{z}/{x}/{y}{r}.png')

// Esri
L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}')
L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}')

// OpenTopoMap
L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png')
```

### API-key providers
- **Mapbox**: Custom styles, vector tiles, geocoding
- **MapTiler**: Vector tiles, terrain, satellite
- **Thunderforest**: Outdoors, transport, cycle maps

---

## Extending Leaflet Classes

### L.Class system
Leaflet uses its own class system (pre-ES6). All classes extend `L.Class`.

```javascript
// Create a new class
const MyClass = L.Class.extend({
  // Default options
  options: { color: 'blue', size: 10 },

  // Constructor
  initialize: function(name, options) {
    this.name = name;
    L.setOptions(this, options);  // Merge with defaults
  },

  // Methods
  greet: function() {
    return 'Hello from ' + this.name;
  }
});

// Instantiate
const instance = new MyClass('Widget', { color: 'red' });
// instance.options.color === 'red'
// instance.options.size === 10 (inherited default)
```

### Subclassing
```javascript
const MySubClass = MyClass.extend({
  options: { depth: 5 },  // Merged with parent options

  // Override parent method
  greet: function() {
    // Call parent method
    return MyClass.prototype.greet.call(this) + ' (extended)';
  }
});
```

### Modifying existing classes (include)
```javascript
// Add or override methods on existing class
L.Marker.include({
  pulse: function() {
    // Add pulsing animation
    const el = this.getElement();
    if (el) el.classList.add('pulse');
    return this;
  }
});
```

### Init hooks
```javascript
// Run code after constructor for all instances (including subclasses)
MyClass.addInitHook(function() {
  this._area = this.options.width * this.options.height;
});

// Or call a method
MyClass.addInitHook('_setupListeners');
```

### Naming conventions
- Class names: `UpperCamelCase` (e.g., `MyPlugin`)
- Methods/properties: `lowerCamelCase`
- Private: prefix `_` (e.g., `_internalState`)
- Factories: `L.myPlugin()` for `L.MyPlugin`
- Plugin namespace: `L.MyPlugin` or `L.TileLayer.MyVariant`

---

## Custom Layers

### Extending L.Layer
For layers that render DOM elements on the map:

```javascript
const PulseLayer = L.Layer.extend({
  initialize: function(latlng, options) {
    this._latlng = L.latLng(latlng);
    L.setOptions(this, options);
  },

  onAdd: function(map) {
    this._map = map;
    // Create DOM element
    this._el = L.DomUtil.create('div', 'pulse-marker');
    // Position it
    const pos = map.latLngToLayerPoint(this._latlng);
    L.DomUtil.setPosition(this._el, pos);
    // Add to appropriate pane
    map.getPane('overlayPane').appendChild(this._el);
    // Update position on map move
    map.on('zoomend viewreset', this._update, this);
  },

  onRemove: function(map) {
    L.DomUtil.remove(this._el);
    map.off('zoomend viewreset', this._update, this);
  },

  _update: function() {
    const pos = this._map.latLngToLayerPoint(this._latlng);
    L.DomUtil.setPosition(this._el, pos);
  }
});
```

### Extending L.GridLayer
For tile-like layers with custom rendering:

```javascript
const CanvasGrid = L.GridLayer.extend({
  createTile: function(coords, done) {
    const tile = document.createElement('canvas');
    const tileSize = this.getTileSize();
    tile.setAttribute('width', tileSize.x);
    tile.setAttribute('height', tileSize.y);

    const ctx = tile.getContext('2d');
    // Draw custom content based on coords.x, coords.y, coords.z
    ctx.fillStyle = 'rgba(255,0,0,0.1)';
    ctx.fillRect(0, 0, tileSize.x, tileSize.y);
    ctx.strokeRect(0, 0, tileSize.x, tileSize.y);
    ctx.fillStyle = 'black';
    ctx.fillText(coords.x + '/' + coords.y + '/' + coords.z, 10, 20);

    // Async: call done(error, tile) when ready
    setTimeout(() => done(null, tile), 0);

    return tile;
  }
});

new CanvasGrid().addTo(map);
```

### Extending L.TileLayer
For tile layers with custom URL logic:

```javascript
const TimeAwareTiles = L.TileLayer.extend({
  initialize: function(url, options) {
    this._timeParam = options.time || 'now';
    L.TileLayer.prototype.initialize.call(this, url, options);
  },

  getTileUrl: function(coords) {
    const url = L.TileLayer.prototype.getTileUrl.call(this, coords);
    return url + '?time=' + encodeURIComponent(this._timeParam);
  },

  setTime: function(time) {
    this._timeParam = time;
    this.redraw();
    return this;
  }
});
```

---

## Custom Controls

```javascript
const InfoPanel = L.Control.extend({
  options: { position: 'topright' },

  onAdd: function(map) {
    const container = L.DomUtil.create('div', 'info-panel');
    container.style.cssText = 'padding:10px;background:white;border-radius:4px;box-shadow:0 1px 5px rgba(0,0,0,.3)';

    // Prevent map interactions when clicking on the control
    L.DomEvent.disableClickPropagation(container);
    L.DomEvent.disableScrollPropagation(container);

    this._container = container;
    this.update('Ready');
    return container;
  },

  onRemove: function(map) {
    // Cleanup if needed
  },

  update: function(content) {
    if (this._container) {
      this._container.textContent = content;
    }
    return this;
  }
});

// Factory function
L.control.infoPanel = function(options) {
  return new InfoPanel(options);
};

// Usage
const panel = L.control.infoPanel().addTo(map);
panel.update('Hover over a feature');
```

### Interactive control with buttons
```javascript
const NavigationControl = L.Control.extend({
  options: { position: 'bottomleft' },

  onAdd: function(map) {
    const container = L.DomUtil.create('div', 'nav-control');
    L.DomEvent.disableClickPropagation(container);

    const btn = L.DomUtil.create('button', 'nav-btn', container);
    btn.textContent = 'Go Home';
    btn.type = 'button';

    L.DomEvent.on(btn, 'click', function() {
      map.setView([51.505, -0.09], 13);
    });

    return container;
  }
});
```
