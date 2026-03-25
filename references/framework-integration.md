# Leaflet Framework Integration

## Table of Contents
1. [React (react-leaflet)](#react-react-leaflet)
2. [Next.js / SSR](#nextjs--ssr)
3. [Vue](#vue)
4. [Angular](#angular)
5. [Svelte](#svelte)
6. [TypeScript](#typescript)
7. [React Native](#react-native)

---

## React (react-leaflet)

### Installation
```bash
npm install react-leaflet leaflet
npm install -D @types/leaflet
```

### Architecture
- react-leaflet is a **binding**, not a replacement — React renders a `<div>`, Leaflet handles all map rendering
- `MapContainer` creates a React context with the Leaflet map instance
- All map components must be descendants of `MapContainer`
- Not compatible with server-side rendering (Leaflet accesses DOM directly)
- Not compatible with React Suspense

### Basic Usage
```tsx
import { MapContainer, TileLayer, Marker, Popup, useMap } from 'react-leaflet';
import 'leaflet/dist/leaflet.css';

function Map() {
  return (
    <MapContainer center={[51.505, -0.09]} zoom={13} style={{ height: '400px' }}>
      <TileLayer
        attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
        url="https://tile.openstreetmap.org/{z}/{x}/{y}.png"
      />
      <Marker position={[51.505, -0.09]}>
        <Popup>Hello world</Popup>
      </Marker>
    </MapContainer>
  );
}
```

### useMap Hook
Access the Leaflet map instance for imperative operations:
```tsx
function FlyToButton({ position }: { position: [number, number] }) {
  const map = useMap();
  return (
    <button onClick={() => map.flyTo(position, 14)}>
      Fly to location
    </button>
  );
}

// Must be inside MapContainer
<MapContainer ...>
  <FlyToButton position={[48.856, 2.352]} />
</MapContainer>
```

### useMapEvents Hook
Subscribe to map events:
```tsx
import { useMapEvents } from 'react-leaflet';

function ClickHandler() {
  useMapEvents({
    click: (e) => {
      console.log('Clicked at', e.latlng);
    },
    zoomend: () => {
      console.log('Zoom changed');
    }
  });
  return null;
}
```

### GeoJSON with react-leaflet
```tsx
import { GeoJSON } from 'react-leaflet';

function GeoLayer({ data }: { data: GeoJSON.FeatureCollection }) {
  return (
    <GeoJSON
      data={data}
      style={(feature) => ({
        fillColor: getColor(feature?.properties.value),
        weight: 2,
        opacity: 1,
        color: 'white',
        fillOpacity: 0.7
      })}
      onEachFeature={(feature, layer) => {
        layer.bindPopup(feature.properties.name);
      }}
    />
  );
}
```

### Key gotcha: Immutable props
Most `MapContainer` props (center, zoom) are **immutable after first render**. To change the view programmatically, use `useMap()`:

```tsx
// WRONG — changing center prop has no effect after initial render
<MapContainer center={dynamicCenter} zoom={zoom}>

// RIGHT — use useMap to update view
function ViewUpdater({ center, zoom }: { center: [number, number]; zoom: number }) {
  const map = useMap();
  useEffect(() => {
    map.setView(center, zoom);
  }, [center, zoom, map]);
  return null;
}

<MapContainer center={initialCenter} zoom={initialZoom}>
  <ViewUpdater center={dynamicCenter} zoom={dynamicZoom} />
</MapContainer>
```

To force full re-initialization, change the `key` prop:
```tsx
<MapContainer key={`map-${resetCounter}`} center={center} zoom={zoom}>
```

### Cleanup
react-leaflet handles cleanup automatically when components unmount. If using the raw Leaflet API alongside react-leaflet via refs or useMap, clean up manually:

```tsx
function CustomLayer() {
  const map = useMap();

  useEffect(() => {
    const layer = L.circleMarker([51.5, -0.09]).addTo(map);
    return () => {
      map.removeLayer(layer);
    };
  }, [map]);

  return null;
}
```

### Performance with large datasets
react-leaflet adds overhead because it wraps each Leaflet object in a React component. For large datasets (10k+ features), consider:

1. **Use the raw Leaflet API** via `useMap()` instead of react-leaflet components
2. **Memoize** expensive GeoJSON computations with `useMemo`
3. **Use Canvas renderer** for many vector features

```tsx
function LargeDataLayer({ data }: { data: GeoJSON.FeatureCollection }) {
  const map = useMap();

  useEffect(() => {
    const layer = L.geoJSON(data, {
      renderer: L.canvas(),
      pointToLayer: (feature, latlng) => L.circleMarker(latlng, { radius: 4 })
    }).addTo(map);

    return () => { map.removeLayer(layer); };
  }, [map, data]);

  return null;
}
```

---

## Next.js / SSR

Leaflet accesses `window`, `document`, and `navigator` on import, which crashes in Node.js environments. The solution is to skip Leaflet during server-side rendering.

### Dynamic import (recommended)
```tsx
// components/Map.tsx — the actual map component (client-only)
'use client';
import { MapContainer, TileLayer, Marker } from 'react-leaflet';
import 'leaflet/dist/leaflet.css';

export default function Map() {
  return (
    <MapContainer center={[51.505, -0.09]} zoom={13} style={{ height: '400px' }}>
      <TileLayer url="https://tile.openstreetmap.org/{z}/{x}/{y}.png" />
      <Marker position={[51.505, -0.09]} />
    </MapContainer>
  );
}
```

```tsx
// pages/index.tsx or app/page.tsx — the page that uses it
import dynamic from 'next/dynamic';

const Map = dynamic(() => import('@/components/Map'), {
  ssr: false,
  loading: () => <div style={{ height: '400px', background: '#f0f0f0' }}>Loading map...</div>
});

export default function Page() {
  return <Map />;
}
```

### Fix default marker icons in Next.js
```tsx
import L from 'leaflet';
import markerIcon from 'leaflet/dist/images/marker-icon.png';
import markerIcon2x from 'leaflet/dist/images/marker-icon-2x.png';
import markerShadow from 'leaflet/dist/images/marker-shadow.png';

// Fix default icon
L.Marker.prototype.options.icon = L.icon({
  iconUrl: markerIcon.src,
  iconRetinaUrl: markerIcon2x.src,
  shadowUrl: markerShadow.src,
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41]
});
```

Or copy images to `public/` and reference them directly.

### App Router (Next.js 13+)
Add `'use client'` directive to any component that imports Leaflet:
```tsx
'use client';
import { MapContainer } from 'react-leaflet';
```

---

## Vue

### vue-leaflet (Vue 3)
```bash
npm install @vue-leaflet/vue-leaflet leaflet
```

```vue
<template>
  <div style="height: 400px">
    <l-map :zoom="13" :center="[51.505, -0.09]">
      <l-tile-layer
        url="https://tile.openstreetmap.org/{z}/{x}/{y}.png"
        attribution="&copy; OpenStreetMap"
      />
      <l-marker :lat-lng="[51.505, -0.09]">
        <l-popup>Hello from Vue!</l-popup>
      </l-marker>
    </l-map>
  </div>
</template>

<script setup>
import { LMap, LTileLayer, LMarker, LPopup } from '@vue-leaflet/vue-leaflet';
import 'leaflet/dist/leaflet.css';
</script>
```

### Accessing the map instance
```vue
<template>
  <l-map ref="mapRef" @ready="onMapReady">
    ...
  </l-map>
</template>

<script setup>
import { ref } from 'vue';

const mapRef = ref(null);

function onMapReady() {
  const map = mapRef.value.leafletObject;
  map.flyTo([48.856, 2.352], 14);
}
</script>
```

### Nuxt.js
Same SSR issue as Next.js. Use `<ClientOnly>`:
```vue
<template>
  <ClientOnly>
    <MapComponent />
  </ClientOnly>
</template>
```

Or dynamic import with `defineAsyncComponent`:
```javascript
const MapComponent = defineAsyncComponent(() => import('./Map.vue'));
```

---

## Angular

### ngx-leaflet
```bash
npm install @asymmetrik/ngx-leaflet leaflet
npm install -D @types/leaflet
```

```typescript
// app.module.ts
import { LeafletModule } from '@asymmetrik/ngx-leaflet';

@NgModule({
  imports: [LeafletModule]
})
export class AppModule {}
```

```typescript
// map.component.ts
import { Component } from '@angular/core';
import * as L from 'leaflet';

@Component({
  selector: 'app-map',
  template: `<div leaflet [leafletOptions]="options" (leafletMapReady)="onMapReady($event)"></div>`,
  styles: [`:host { display: block; height: 400px; } div { height: 100%; }`]
})
export class MapComponent {
  options: L.MapOptions = {
    layers: [L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 18 })],
    zoom: 13,
    center: L.latLng(51.505, -0.09)
  };

  onMapReady(map: L.Map) {
    L.marker([51.505, -0.09]).addTo(map).bindPopup('Hello Angular!');
  }
}
```

---

## Svelte

Svelte's lifecycle aligns well with imperative APIs. Many developers use Leaflet directly.

### Direct usage
```svelte
<script>
  import { onMount, onDestroy } from 'svelte';
  import L from 'leaflet';
  import 'leaflet/dist/leaflet.css';

  let mapContainer;
  let map;

  onMount(() => {
    map = L.map(mapContainer).setView([51.505, -0.09], 13);

    L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; OpenStreetMap'
    }).addTo(map);

    L.marker([51.505, -0.09]).addTo(map).bindPopup('Hello Svelte!');
  });

  onDestroy(() => {
    if (map) map.remove();
  });
</script>

<div bind:this={mapContainer} style="height: 400px; width: 100%;"></div>
```

### SvelteKit (SSR)
```svelte
<script>
  import { onMount, onDestroy } from 'svelte';
  import { browser } from '$app/environment';

  let mapContainer;
  let map;

  onMount(async () => {
    if (!browser) return;
    const L = (await import('leaflet')).default;
    await import('leaflet/dist/leaflet.css');

    map = L.map(mapContainer).setView([51.505, -0.09], 13);
    L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);
  });

  onDestroy(() => {
    if (map) map.remove();
  });
</script>

<div bind:this={mapContainer} style="height: 400px;"></div>
```

---

## TypeScript

### Setup
```bash
npm install leaflet @types/leaflet
```

### Key Types
```typescript
import L, {
  Map,
  MapOptions,
  TileLayer,
  Marker,
  MarkerOptions,
  Icon,
  IconOptions,
  DivIcon,
  DivIconOptions,
  LatLng,
  LatLngExpression,
  LatLngBounds,
  LatLngBoundsExpression,
  Point,
  Layer,
  LayerGroup,
  FeatureGroup,
  GeoJSON as GeoJSONLayer,
  Popup,
  PopupOptions,
  Tooltip,
  TooltipOptions,
  Control,
  Path,
  PathOptions,
  Polyline,
  PolylineOptions,
  Polygon,
  Circle,
  CircleMarker,
  CircleMarkerOptions,
  Rectangle,
  LeafletEvent,
  LeafletMouseEvent,
  LeafletKeyboardEvent,
  Renderer,
  SVG as SVGRenderer,
  Canvas as CanvasRenderer
} from 'leaflet';
```

### Typed map initialization
```typescript
import L, { MapOptions, LatLngExpression } from 'leaflet';
import 'leaflet/dist/leaflet.css';

const center: LatLngExpression = [51.505, -0.09];

const options: MapOptions = {
  center,
  zoom: 13,
  minZoom: 2,
  maxZoom: 18,
  zoomControl: true
};

const map: L.Map = L.map('map', options);

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
  attribution: '&copy; OpenStreetMap',
  crossOrigin: true
}).addTo(map);
```

### Typed GeoJSON
```typescript
import L from 'leaflet';
import type { Feature, FeatureCollection, Geometry } from 'geojson';

interface CityProperties {
  name: string;
  population: number;
  country: string;
}

type CityFeature = Feature<Geometry, CityProperties>;
type CityCollection = FeatureCollection<Geometry, CityProperties>;

const layer = L.geoJSON<CityProperties>(cityData, {
  onEachFeature: (feature: CityFeature, layer: L.Layer) => {
    layer.bindPopup(`${feature.properties.name}: ${feature.properties.population}`);
  },
  style: (feature?: CityFeature) => ({
    fillColor: feature && feature.properties.population > 1000000 ? 'red' : 'blue',
    weight: 2
  })
});
```

### Extending types for plugins
When a plugin doesn't have types, extend the Leaflet namespace:

```typescript
// types/leaflet-heat.d.ts
import * as L from 'leaflet';

declare module 'leaflet' {
  function heatLayer(
    latlngs: Array<[number, number] | [number, number, number]>,
    options?: HeatLayerOptions
  ): HeatLayer;

  interface HeatLayerOptions {
    radius?: number;
    blur?: number;
    maxZoom?: number;
    max?: number;
    minOpacity?: number;
    gradient?: Record<number, string>;
  }

  interface HeatLayer extends Layer {
    setLatLngs(latlngs: Array<[number, number] | [number, number, number]>): this;
    addLatLng(latlng: [number, number] | [number, number, number]): this;
    setOptions(options: HeatLayerOptions): this;
    redraw(): this;
  }
}
```

---

## React Native

Leaflet cannot run directly in React Native because it requires a DOM. Two approaches:

### WebView approach
Embed Leaflet in a WebView with a bridge for communication:

```tsx
import { WebView } from 'react-native-webview';

const mapHtml = `
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <style>html, body, #map { height: 100%; margin: 0; }</style>
</head>
<body>
  <div id="map"></div>
  <script>
    const map = L.map('map').setView([51.505, -0.09], 13);
    L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);

    map.on('click', function(e) {
      window.ReactNativeWebView.postMessage(JSON.stringify({
        type: 'mapClick',
        latlng: e.latlng
      }));
    });

    // Receive messages from React Native
    window.addEventListener('message', function(event) {
      const data = JSON.parse(event.data);
      if (data.type === 'setView') {
        map.setView(data.center, data.zoom);
      }
    });
  </script>
</body>
</html>
`;

function MapScreen() {
  const webViewRef = useRef(null);

  const handleMessage = (event) => {
    const data = JSON.parse(event.nativeEvent.data);
    if (data.type === 'mapClick') {
      console.log('Map clicked at', data.latlng);
    }
  };

  const sendToMap = (message) => {
    webViewRef.current?.postMessage(JSON.stringify(message));
  };

  return (
    <WebView
      ref={webViewRef}
      source={{ html: mapHtml }}
      onMessage={handleMessage}
      style={{ flex: 1 }}
    />
  );
}
```

### Offline tiles for WebView
For offline support, embed tile images in the app bundle and serve them via local file URLs or a local HTTP server. Generate a manifest of available tiles and reference them in the tile layer URL template.

### Alternative: react-native-maps
For native map performance, use `react-native-maps` instead of Leaflet. It uses Apple Maps on iOS and Google Maps on Android. However, it does not support custom tile layers as flexibly as Leaflet.
