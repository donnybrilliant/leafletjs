# Leaflet Performance Optimization

## Table of Contents
1. [Rendering Strategies](#rendering-strategies)
2. [Marker Strategies by Scale](#marker-strategies-by-scale)
3. [Viewport-Based Loading](#viewport-based-loading)
4. [Data Chunking and Progressive Loading](#data-chunking-and-progressive-loading)
5. [Web Workers](#web-workers)
6. [Spatial Indexing](#spatial-indexing)
7. [Memory Management](#memory-management)
8. [Tile Performance](#tile-performance)
9. [React-Specific Optimization](#react-specific-optimization)
10. [Benchmarks and Thresholds](#benchmarks-and-thresholds)

---

## Rendering Strategies

Leaflet supports three rendering approaches, each with different performance characteristics:

### SVG (default)
- Each shape is a DOM element
- Best for: < 1,000 interactive features
- Pro: Full DOM event support, CSS styling, easy debugging
- Con: DOM bloat causes slowdown with many elements

### Canvas
- All shapes render to a single `<canvas>` element
- Best for: 1,000 - 100,000 features
- Pro: No DOM bloat, much faster rendering
- Con: Slightly less precise hit detection

```javascript
// Set Canvas as default renderer
const map = L.map('map', {
  renderer: L.canvas()
});

// Or per-layer
L.circleMarker(latlng, {
  renderer: L.canvas(),
  radius: 4
}).addTo(map);
```

Use `L.circleMarker` instead of `L.marker` when using Canvas — regular markers are DOM elements regardless of renderer.

### WebGL
- GPU-accelerated rendering
- Best for: 100,000+ features
- Requires plugins:

```javascript
// Leaflet.glify — WebGL points, lines, polygons
import glify from 'leaflet.glify';

glify.shapes({
  map: map,
  data: largeGeoJSON,
  color: { r: 0.2, g: 0.5, b: 0.8, a: 0.8 },
  click: (e, feature) => console.log(feature)
});

glify.points({
  map: map,
  data: pointData,  // GeoJSON FeatureCollection
  size: 10,
  color: { r: 1, g: 0, b: 0, a: 1 },
  click: (e, point) => console.log(point)
});
```

---

## Marker Strategies by Scale

### < 100 markers
Use plain `L.marker`. No optimization needed.

### 100 - 10,000 markers
Use **Leaflet.markercluster**:
```javascript
const markers = L.markerClusterGroup({
  chunkedLoading: true,       // Load in chunks to prevent UI freeze
  chunkInterval: 200,         // ms between chunks
  chunkDelay: 50,             // ms delay between chunks
  maxClusterRadius: 80,       // Cluster radius in pixels
  disableClusteringAtZoom: 16 // Show individual markers at high zoom
});

// Always use bulk operations
const markerArray = data.map(d => L.marker([d.lat, d.lng]));
markers.addLayers(markerArray);  // Much faster than individual addLayer
map.addLayer(markers);
```

### 10,000 - 100,000 markers
Switch to **Canvas renderer** with `L.circleMarker`:
```javascript
const map = L.map('map', { renderer: L.canvas() });

data.forEach(d => {
  L.circleMarker([d.lat, d.lng], {
    radius: 4,
    fillColor: '#ff7800',
    color: '#000',
    weight: 1,
    fillOpacity: 0.8
  }).addTo(map);
});
```

Or use **Supercluster** for clustering:
```javascript
import Supercluster from 'supercluster';

const index = new Supercluster({
  radius: 40,
  maxZoom: 16,
  minPoints: 2
});

index.load(geoJsonPoints);

function updateMarkers() {
  const bounds = map.getBounds();
  const bbox = [
    bounds.getWest(), bounds.getSouth(),
    bounds.getEast(), bounds.getNorth()
  ];
  const zoom = Math.floor(map.getZoom());
  const clusters = index.getClusters(bbox, zoom);

  // Clear and re-add only visible clusters
  clusterLayer.clearLayers();
  clusters.forEach(renderCluster);
}

map.on('moveend', updateMarkers);
```

### 100,000+ markers
Use **WebGL** (Leaflet.glify) or **Vector Tiles** (Leaflet.VectorGrid):

```javascript
// Vector tiles — server pre-processes data into tiles
L.vectorGrid.protobuf('https://tiles.example.com/{z}/{x}/{y}.pbf', {
  rendererFactory: L.canvas.tile,
  vectorTileLayerStyles: {
    points: { radius: 3, fillColor: '#ff0', fillOpacity: 0.8 }
  }
}).addTo(map);
```

---

## Viewport-Based Loading

Only render features within the current map bounds. This is one of the most effective optimizations:

```javascript
let allData = [];  // Full dataset
const displayLayer = L.layerGroup().addTo(map);

function updateVisible() {
  const bounds = map.getBounds();
  displayLayer.clearLayers();

  allData
    .filter(d => bounds.contains([d.lat, d.lng]))
    .forEach(d => {
      L.circleMarker([d.lat, d.lng], { radius: 4 })
        .addTo(displayLayer);
    });
}

map.on('moveend', L.Util.throttle(updateVisible, 200));
```

### With spatial index for faster filtering
```javascript
import RBush from 'rbush';

const tree = new RBush();

// Load data into spatial index
tree.load(data.map(d => ({
  minX: d.lng, minY: d.lat,
  maxX: d.lng, maxY: d.lat,
  data: d
})));

function updateVisible() {
  const b = map.getBounds();
  const results = tree.search({
    minX: b.getWest(), minY: b.getSouth(),
    maxX: b.getEast(), maxY: b.getNorth()
  });

  displayLayer.clearLayers();
  results.forEach(r => {
    L.circleMarker([r.data.lat, r.data.lng]).addTo(displayLayer);
  });
}
```

---

## Data Chunking and Progressive Loading

Load large datasets in chunks to avoid blocking the UI:

```javascript
async function loadDataInChunks(data, chunkSize = 500) {
  const layer = L.layerGroup().addTo(map);

  for (let i = 0; i < data.length; i += chunkSize) {
    const chunk = data.slice(i, i + chunkSize);

    chunk.forEach(d => {
      L.circleMarker([d.lat, d.lng], { radius: 3 }).addTo(layer);
    });

    // Yield to the browser for UI updates
    await new Promise(resolve => requestAnimationFrame(resolve));

    // Optional: update progress
    const progress = Math.min(100, Math.round((i + chunkSize) / data.length * 100));
    updateProgressBar(progress);
  }
}
```

---

## Web Workers

Offload heavy data processing (parsing, filtering, clustering) to background threads:

```javascript
// worker.js
importScripts('https://unpkg.com/supercluster@8/dist/supercluster.min.js');

let index;

self.onmessage = function(e) {
  const { type, data } = e.data;

  if (type === 'load') {
    index = new Supercluster({ radius: 40, maxZoom: 16 });
    index.load(data.points);
    self.postMessage({ type: 'loaded' });
  }

  if (type === 'getClusters') {
    const clusters = index.getClusters(data.bbox, data.zoom);
    self.postMessage({ type: 'clusters', data: clusters });
  }
};
```

```javascript
// main.js
const worker = new Worker('worker.js');

worker.postMessage({ type: 'load', data: { points: geoJsonPoints } });

worker.onmessage = function(e) {
  if (e.data.type === 'clusters') {
    renderClusters(e.data.data);
  }
};

map.on('moveend', () => {
  const bounds = map.getBounds();
  worker.postMessage({
    type: 'getClusters',
    data: {
      bbox: [bounds.getWest(), bounds.getSouth(), bounds.getEast(), bounds.getNorth()],
      zoom: Math.floor(map.getZoom())
    }
  });
});
```

---

## Spatial Indexing

For fast geospatial queries on large datasets:

### RBush (R-tree)
```bash
npm install rbush
```
Best for: Point-in-rectangle queries, nearest-neighbor searches.

### @terraformer/spatial
```bash
npm install @terraformer/spatial
```
Outperforms Turf.js for containment checks on 100k+ objects. Use for point-in-polygon queries.

### geojson-vt (GeoJSON Vector Tiles)
```bash
npm install geojson-vt
```
Slices GeoJSON into vector tiles client-side. Used by Leaflet.VectorGrid internally.

---

## Memory Management

### Preventing leaks

1. **Always clean up the map**
```javascript
// When done with the map
map.off();                     // Remove all event listeners
map.remove();                  // Destroy map instance
mapContainer = null;           // Release DOM reference
```

2. **Clear layers before re-adding**
```javascript
// Bad — accumulates layers
data.forEach(d => L.marker([d.lat, d.lng]).addTo(map));

// Good — clear first
layerGroup.clearLayers();
data.forEach(d => L.marker([d.lat, d.lng]).addTo(layerGroup));
```

3. **Remove event listeners**
```javascript
// Named function for easy removal
function onMapClick(e) { /* ... */ }
map.on('click', onMapClick);

// Later
map.off('click', onMapClick);
```

4. **DOM event cleanup**
```javascript
const el = document.getElementById('control');
L.DomEvent.on(el, 'click', handler);

// Cleanup
L.DomEvent.off(el, 'click', handler);
```

### Monitoring memory
```javascript
// Check memory during development
if (window.performance && window.performance.memory) {
  console.log('Used JS Heap:', Math.round(
    window.performance.memory.usedJSHeapSize / 1048576
  ) + ' MB');
}
```

---

## Tile Performance

### Retina detection
```javascript
L.tileLayer(url, {
  detectRetina: true  // Loads @2x tiles on retina displays
});
```

### Tile preloading
```javascript
L.tileLayer(url, {
  keepBuffer: 4,          // Keep 4 tiles beyond viewport (default 2)
  updateWhenIdle: false,   // Update while panning (smoother but uses more bandwidth)
  updateWhenZooming: true  // Update during zoom animation
});
```

### Subdomain rotation
```javascript
// Browsers limit concurrent connections per domain
// Use subdomains to parallelize tile downloads
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  subdomains: 'abc'  // Rotates through a.tile..., b.tile..., c.tile...
});
```

### Error handling
```javascript
L.tileLayer(url, {
  errorTileUrl: '/fallback-tile.png',  // Show when tile fails
  maxNativeZoom: 18,                   // Upscale beyond this zoom
  minNativeZoom: 0                     // Downscale below this zoom
});
```

---

## React-Specific Optimization

### Memoize expensive computations
```tsx
const styledGeoJSON = useMemo(() => {
  return processGeoJSON(rawData);
}, [rawData]);

// Only re-renders when rawData changes
<GeoJSON data={styledGeoJSON} style={styleFunction} />
```

### Avoid unnecessary re-renders
```tsx
// Use React.memo for map sub-components
const MarkerLayer = React.memo(({ markers }) => {
  return markers.map(m => (
    <Marker key={m.id} position={[m.lat, m.lng]} />
  ));
});
```

### Use raw Leaflet for performance-critical layers
react-leaflet wraps each Leaflet object in a React component. For 10k+ features, this can add 10x overhead compared to raw Leaflet:

```tsx
function PerformanceLayer({ data }) {
  const map = useMap();

  useEffect(() => {
    const layer = L.geoJSON(data, {
      renderer: L.canvas(),
      pointToLayer: (f, ll) => L.circleMarker(ll, { radius: 3 })
    }).addTo(map);

    return () => map.removeLayer(layer);
  }, [map, data]);

  return null;
}
```

### Throttle map event handlers
```tsx
function ThrottledHandler() {
  const map = useMap();

  useEffect(() => {
    const handler = L.Util.throttle(() => {
      // Expensive operation on every move
      updateVisibleFeatures(map.getBounds());
    }, 200);

    map.on('moveend', handler);
    return () => map.off('moveend', handler);
  }, [map]);

  return null;
}
```

---

## Benchmarks and Thresholds

These are approximate guidelines based on community benchmarks:

| Features | Renderer | Expected Performance |
|----------|----------|---------------------|
| 100 | SVG (default) | Instant, no issues |
| 1,000 | SVG | Slight delay on initial render |
| 5,000 | SVG | Noticeable lag, switch to Canvas |
| 10,000 | Canvas | Smooth rendering, ~1s initial load |
| 50,000 | Canvas + clustering | Smooth with Supercluster |
| 100,000 | Canvas | Acceptable, 2-5s initial load |
| 500,000 | Supercluster | 1-2s clustering (vs 6min with markercluster) |
| 1,000,000+ | WebGL (glify) or Vector Tiles | Requires server-side tiling or WebGL |

### Key performance rules
1. Never add 10k+ DOM markers — use Canvas or cluster
2. Always use bulk operations (`addLayers` not repeated `addLayer`)
3. Throttle event handlers on `moveend`/`zoomend`
4. Use viewport-based loading for any dataset > 1,000 items
5. Consider Web Workers for datasets > 50,000 items
6. Profile with Chrome DevTools Performance tab — look for long tasks and excessive paint/layout
