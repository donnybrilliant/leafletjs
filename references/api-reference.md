# Leaflet.js API Reference

Complete reference for Leaflet 1.9.4. Organized by class.

## Table of Contents
1. [Map](#map)
2. [TileLayer](#tilelayer)
3. [Marker](#marker)
4. [Popup](#popup)
5. [Tooltip](#tooltip)
6. [Path Options](#path-options)
7. [Polyline, Polygon, Rectangle](#polyline-polygon-rectangle)
8. [Circle and CircleMarker](#circle-and-circlemarker)
9. [Icon and DivIcon](#icon-and-divicon)
10. [GeoJSON](#geojson)
11. [LayerGroup and FeatureGroup](#layergroup-and-featuregroup)
12. [Controls](#controls)
13. [LatLng, Bounds, Point](#latlng-bounds-point)
14. [Events](#events)
15. [Utility Classes](#utility-classes)
16. [Renderers](#renderers)
17. [CRS](#crs)

---

## Map

### Constructor
```javascript
L.map(id | element, options?)
```

### Options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `center` | LatLng | undefined | Initial center |
| `zoom` | Number | undefined | Initial zoom level |
| `minZoom` | Number | * | Minimum zoom level |
| `maxZoom` | Number | * | Maximum zoom level |
| `layers` | Layer[] | [] | Initial layers |
| `maxBounds` | LatLngBounds | null | Restricts view |
| `renderer` | Renderer | * | Default SVG or Canvas |
| `zoomSnap` | Number | 1 | Forces zoom to multiples of this |
| `zoomDelta` | Number | 1 | Zoom change per +/- click |
| `dragging` | Boolean | true | Allow map dragging |
| `touchZoom` | Boolean/String | * | Pinch zoom; `'center'` to zoom to center |
| `scrollWheelZoom` | Boolean/String | true | `'center'` to zoom to center |
| `doubleClickZoom` | Boolean/String | true | Double-click zoom |
| `boxZoom` | Boolean | true | Shift+drag zoom |
| `keyboard` | Boolean | true | Keyboard navigation |
| `inertia` | Boolean | * | Momentum after panning |
| `worldCopyJump` | Boolean | false | Jump to original world copy when panning |
| `maxBoundsViscosity` | Number | 0.0 | 0 = free, 1 = hard boundary |
| `zoomAnimation` | Boolean | true | Tile zoom animation |
| `fadeAnimation` | Boolean | true | Tile fade animation |
| `attributionControl` | Boolean | true | Show attribution control |
| `zoomControl` | Boolean | true | Show zoom control |
| `wheelPxPerZoomLevel` | Number | 60 | Mousewheel pixels per zoom level |
| `wheelDebounceTime` | Number | 40 | Wheel scroll debounce in ms |
| `tap` | Boolean | true | Enable tap handler (mobile) |

### View Methods
```javascript
map.setView(latlng, zoom, options?)  // Set center and zoom
map.setZoom(zoom, options?)          // Set zoom only
map.zoomIn(delta?, options?)         // Zoom in by delta (default 1)
map.zoomOut(delta?, options?)        // Zoom out by delta
map.setZoomAround(latlng, zoom)      // Zoom keeping latlng fixed
map.fitBounds(bounds, options?)      // Fit view to bounds
map.fitWorld(options?)               // Fit entire world
map.panTo(latlng, options?)          // Pan to location
map.panBy(offset, options?)          // Pan by pixel offset
map.flyTo(latlng, zoom?, options?)   // Animated pan+zoom
map.flyToBounds(bounds, options?)    // Animated fit bounds
map.setMaxBounds(bounds)             // Set view boundary
map.setMinZoom(zoom)                 // Dynamic min zoom
map.setMaxZoom(zoom)                 // Dynamic max zoom
map.invalidateSize(options?)         // Recalculate after resize
map.stop()                           // Stop current animation
```

### Getters
```javascript
map.getCenter()       // Returns LatLng
map.getZoom()         // Returns Number
map.getBounds()       // Returns LatLngBounds
map.getMinZoom()      // Returns Number
map.getMaxZoom()      // Returns Number
map.getBoundsZoom(bounds, inside?, padding?)  // Zoom level for bounds
map.getSize()         // Returns Point (container size in px)
map.getPixelBounds()  // Returns Bounds (pixel bounds of view)
map.getPixelOrigin()  // Returns Point
map.getPixelWorldBounds(zoom?)  // Returns Bounds
```

### Layer Methods
```javascript
map.addLayer(layer)        // Add layer
map.removeLayer(layer)     // Remove layer
map.hasLayer(layer)        // Returns Boolean
map.eachLayer(fn, context?) // Iterate all layers
```

### Popup/Tooltip
```javascript
map.openPopup(popup)       // Open popup
map.openPopup(content, latlng, options?)  // Shorthand
map.closePopup(popup?)     // Close popup
map.openTooltip(tooltip)   // Open tooltip
map.closeTooltip(tooltip?) // Close tooltip
```

### Conversion Methods
```javascript
map.latLngToContainerPoint(latlng)  // LatLng to container pixel
map.containerPointToLatLng(point)   // Container pixel to LatLng
map.latLngToLayerPoint(latlng)      // LatLng to layer pixel
map.layerPointToLatLng(point)       // Layer pixel to LatLng
map.project(latlng, zoom?)         // LatLng to world pixel
map.unproject(point, zoom?)        // World pixel to LatLng
map.distance(latlng1, latlng2)     // Distance in meters
```

### Geolocation
```javascript
map.locate(options?)     // Start geolocation
map.stopLocate()         // Stop watching
```
Options: `watch` (Boolean), `setView` (Boolean), `maxZoom` (Number), `timeout` (Number, ms), `maximumAge` (Number, ms), `enableHighAccuracy` (Boolean)

### Other
```javascript
map.getContainer()       // Returns HTMLElement
map.getPane(name)        // Returns HTMLElement
map.createPane(name, container?)  // Create custom pane
map.remove()             // Destroy map and clean up
```

---

## TileLayer

### Constructor
```javascript
L.tileLayer(urlTemplate, options?)
```

URL tokens: `{z}` (zoom), `{x}` (tile x), `{y}` (tile y), `{r}` (retina `@2x` or empty), `{s}` (subdomain)

### Options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `minZoom` | Number | 0 | Minimum zoom to display tiles |
| `maxZoom` | Number | 18 | Maximum zoom to display tiles |
| `maxNativeZoom` | Number | null | Max zoom tiles exist for (upscales beyond) |
| `minNativeZoom` | Number | null | Min zoom tiles exist for |
| `subdomains` | String/Array | 'abc' | Subdomain rotation |
| `errorTileUrl` | String | '' | URL for failed tiles |
| `zoomOffset` | Number | 0 | Added to zoom in tile URL |
| `tms` | Boolean | false | TMS (inverted Y axis) |
| `zoomReverse` | Boolean | false | Reversed zoom numbering |
| `detectRetina` | Boolean | false | Retina tile detection |
| `crossOrigin` | Boolean/String | false | CORS setting |
| `attribution` | String | null | Attribution text |
| `tileSize` | Number/Point | 256 | Tile dimensions |
| `opacity` | Number | 1.0 | Layer opacity |
| `updateWhenIdle` | Boolean | (mobile) | Update only on drag end |
| `updateWhenZooming` | Boolean | true | Update during zoom animation |
| `keepBuffer` | Number | 2 | Buffer tiles outside viewport |
| `bounds` | LatLngBounds | null | Only load tiles within bounds |
| `noWrap` | Boolean | false | Don't repeat across dateline |

### Methods
```javascript
layer.setUrl(url, noRedraw?)  // Change tile URL
layer.getTileUrl(coords)      // Get URL for specific tile coords
layer.setOpacity(opacity)     // Set opacity 0-1
layer.setZIndex(zIndex)       // Set z-index
layer.bringToFront()          // Move to top
layer.bringToBack()           // Move to bottom
layer.redraw()                // Force redraw
layer.isLoading()             // Returns Boolean
```

### Events
`tileload`, `tileerror`, `tileabort`, `tileunload`, `loading`, `load`

---

## Marker

### Constructor
```javascript
L.marker(latlng, options?)
```

### Options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `icon` | Icon | Default blue | Marker icon |
| `draggable` | Boolean | false | Draggable marker |
| `keyboard` | Boolean | true | Keyboard focusable |
| `title` | String | '' | Hover tooltip text |
| `alt` | String | 'Marker' | Alt text for accessibility |
| `zIndexOffset` | Number | 0 | z-index offset |
| `opacity` | Number | 1.0 | Opacity |
| `riseOnHover` | Boolean | false | Rise above others on hover |
| `riseOffset` | Number | 250 | Rise z-index offset |
| `autoPan` | Boolean | false | Pan map to keep popup visible |
| `autoPanPadding` | Point | [50,50] | Auto-pan margin |

### Methods
```javascript
marker.getLatLng()             // Returns LatLng
marker.setLatLng(latlng)       // Move marker
marker.getIcon()               // Returns Icon
marker.setIcon(icon)           // Change icon
marker.setOpacity(opacity)     // Set opacity
marker.setZIndexOffset(offset) // Set z-index offset
marker.bindPopup(content, options?)    // Attach popup
marker.openPopup()             // Open popup
marker.closePopup()            // Close popup
marker.togglePopup()           // Toggle popup
marker.isPopupOpen()           // Returns Boolean
marker.bindTooltip(content, options?)  // Attach tooltip
marker.openTooltip()           // Open tooltip
marker.closeTooltip()          // Close tooltip
marker.toGeoJSON(precision?)   // Returns GeoJSON Feature
```

### Events
`click`, `dblclick`, `mousedown`, `mouseup`, `mouseover`, `mouseout`, `contextmenu`, `move`, `dragstart`, `movestart`, `drag`, `dragend`, `moveend`, `add`, `remove`, `popupopen`, `popupclose`, `tooltipopen`, `tooltipclose`

---

## Popup

### Constructor
```javascript
L.popup(options?, source?)
```

### Options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `maxWidth` | Number | 300 | Max width in pixels |
| `minWidth` | Number | 50 | Min width |
| `maxHeight` | Number | null | Max height (scrollable beyond) |
| `autoPan` | Boolean | true | Pan map to show popup |
| `autoPanPadding` | Point | [5,5] | Pan margin |
| `keepInView` | Boolean | false | Re-pan on map move |
| `closeButton` | Boolean | true | Show close button |
| `autoClose` | Boolean | true | Close when another opens |
| `closeOnEscapeKey` | Boolean | true | Close on Escape |
| `closeOnClick` | Boolean | * | Close on map click |
| `offset` | Point | [0,7] | Pixel offset from anchor |
| `className` | String | '' | Extra CSS class |

### Methods
```javascript
popup.openOn(map)              // Open on map (closes others)
popup.close()                  // Close popup
popup.setLatLng(latlng)        // Set position
popup.setContent(content)      // Set content (string or Element)
popup.getContent()             // Get content
popup.update()                 // Update layout
popup.isOpen()                 // Returns Boolean
popup.getElement()             // Returns HTMLElement
```

---

## Tooltip

### Options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `direction` | String | 'auto' | 'top', 'bottom', 'left', 'right', 'center' |
| `permanent` | Boolean | false | Always visible |
| `sticky` | Boolean | false | Follows mouse |
| `opacity` | Number | 0.9 | Opacity |
| `offset` | Point | [0,0] | Pixel offset |
| `pane` | String | 'tooltipPane' | Map pane |
| `interactive` | Boolean | false | Clickable |

---

## Path Options

Base styling for all vector layers (Polyline, Polygon, Circle, etc.):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `stroke` | Boolean | true | Draw stroke |
| `color` | String | '#3388ff' | Stroke color |
| `weight` | Number | 3 | Stroke width in px |
| `opacity` | Number | 1.0 | Stroke opacity |
| `lineCap` | String | 'round' | Line cap shape |
| `lineJoin` | String | 'round' | Line join shape |
| `dashArray` | String | null | Dash pattern (e.g. '5,10') |
| `dashOffset` | String | null | Dash offset |
| `fill` | Boolean | depends | Fill shape |
| `fillColor` | String | * | Fill color (inherits `color`) |
| `fillOpacity` | Number | 0.2 | Fill opacity |
| `fillRule` | String | 'evenodd' | SVG fill rule |
| `interactive` | Boolean | true | Fire mouse events |
| `className` | String | '' | Extra CSS class |
| `renderer` | Renderer | * | SVG or Canvas instance |
| `pane` | String | 'overlayPane' | Target pane |
| `bubblingMouseEvents` | Boolean | true | Bubble events to map |

### Path Methods
```javascript
path.setStyle(style)      // Update styling
path.bringToFront()       // Raise z-order
path.bringToBack()        // Lower z-order
path.redraw()             // Force redraw
```

---

## Polyline, Polygon, Rectangle

### Polyline
```javascript
L.polyline(latlngs, options?)
```
Methods: `setLatLngs(latlngs)`, `getLatLngs()`, `addLatLng(latlng, latlngs?)`, `getCenter()`, `getBounds()`, `toGeoJSON(precision?)`

### Polygon
```javascript
L.polygon(latlngs, options?)
```
Same as Polyline. Supports holes via nested arrays: `[[outer], [hole1], [hole2]]`

### Rectangle
```javascript
L.rectangle(bounds, options?)
```
Methods: `setBounds(bounds)`, `getBounds()`

---

## Circle and CircleMarker

### Circle
```javascript
L.circle(latlng, options?)  // radius in meters
L.circle(latlng, radius, options?)  // legacy
```
Options: All Path options + `radius` (Number, meters)

### CircleMarker
```javascript
L.circleMarker(latlng, options?)
```
Options: All Path options + `radius` (Number, pixels, default 10)

### Shared Methods
```javascript
shape.setLatLng(latlng)    // Move
shape.getLatLng()          // Get position
shape.setRadius(radius)    // Resize
shape.getRadius()          // Get radius
shape.getBounds()          // Get bounding box
shape.toGeoJSON(precision?) // Export
```

---

## Icon and DivIcon

### Icon
```javascript
L.icon(options)
```

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `iconUrl` | String | Yes | Image URL |
| `iconRetinaUrl` | String | No | 2x image URL |
| `iconSize` | Point | No | Icon size [w,h] |
| `iconAnchor` | Point | No | Anchor point (tip of icon) |
| `popupAnchor` | Point | No | Popup offset from anchor |
| `tooltipAnchor` | Point | No | Tooltip offset |
| `shadowUrl` | String | No | Shadow image URL |
| `shadowRetinaUrl` | String | No | 2x shadow URL |
| `shadowSize` | Point | No | Shadow size |
| `shadowAnchor` | Point | No | Shadow anchor |
| `className` | String | No | Extra CSS class |

### DivIcon
```javascript
L.divIcon(options)
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `html` | String/Element | '' | Inner HTML or Element |
| `bgPos` | Point | [0,0] | Background position |
| `iconSize` | Point | [12,12] | Icon size |
| `iconAnchor` | Point | null | Anchor point |
| `popupAnchor` | Point | [0,0] | Popup offset |
| `className` | String | 'leaflet-div-icon' | CSS class |

---

## GeoJSON

### Constructor
```javascript
L.geoJSON(data?, options?)
```

### Options
| Option | Type | Description |
|--------|------|-------------|
| `pointToLayer` | Function(feature, latlng) | Custom marker for points |
| `style` | Function(feature) or Object | Style for paths |
| `onEachFeature` | Function(feature, layer) | Called per feature |
| `filter` | Function(feature) | Return false to exclude |
| `coordsToLatLng` | Function(coords) | Custom coord conversion |
| `markersInheritOptions` | Boolean | Markers inherit layer options |

### Methods
```javascript
geojson.addData(data)            // Add more GeoJSON
geojson.resetStyle(layer?)       // Reset to original style
geojson.setStyle(style)          // Apply new style to all
geojson.getLayers()              // Get all sub-layers
geojson.getLayer(id)             // Get layer by internal ID
geojson.getBounds()              // Get bounding box
```

### Static Methods
```javascript
L.GeoJSON.coordsToLatLng(coords)           // [lng,lat] to LatLng
L.GeoJSON.coordsToLatLngs(coords, levelsDeep, fn)
L.GeoJSON.latLngToCoords(latlng, precision?)
L.GeoJSON.latLngsToCoords(latlngs, levelsDeep, closed?, precision?)
L.GeoJSON.asFeature(geojson)               // Wrap geometry as Feature
```

---

## LayerGroup and FeatureGroup

### LayerGroup
```javascript
L.layerGroup(layers?, options?)
```
Methods: `addLayer(layer)`, `removeLayer(layer|id)`, `hasLayer(layer)`, `clearLayers()`, `getLayers()`, `getLayer(id)`, `eachLayer(fn)`, `toGeoJSON(precision?)`

### FeatureGroup
Extends LayerGroup. Adds: `bindPopup(content)`, `bindTooltip(content)`, `getBounds()`, `setStyle(style)`, `bringToFront()`, `bringToBack()`

Events: `layeradd`, `layerremove`

---

## Controls

### Control.Zoom (default)
```javascript
L.control.zoom({ position: 'topleft', zoomInText: '+', zoomOutText: '-' })
```

### Control.Attribution (default)
```javascript
L.control.attribution({ position: 'bottomright', prefix: 'Leaflet' })
```
Methods: `setPrefix(prefix)`, `addAttribution(text)`, `removeAttribution(text)`

### Control.Layers
```javascript
L.control.layers(baseLayers?, overlays?, options?)
```
Options: `collapsed` (true), `autoZIndex` (true), `hideSingleBase` (false), `sortLayers` (false), `sortFunction`

Methods: `addBaseLayer(layer, name)`, `addOverlay(layer, name)`, `removeLayer(layer)`, `expand()`, `collapse()`

Events: `baselayerchange`, `overlayadd`, `overlayremove`

### Control.Scale
```javascript
L.control.scale({ position: 'bottomleft', maxWidth: 100, metric: true, imperial: true })
```

### Custom Control
```javascript
const MyControl = L.Control.extend({
  options: { position: 'topright' },
  onAdd: function(map) {
    const container = L.DomUtil.create('div', 'my-control');
    L.DomEvent.disableClickPropagation(container);
    // ... build UI ...
    return container;
  },
  onRemove: function(map) {
    // cleanup
  }
});
```

### Position Values
`'topleft'`, `'topright'`, `'bottomleft'`, `'bottomright'`

---

## LatLng, Bounds, Point

### LatLng
```javascript
L.latLng(lat, lng, alt?)
L.latLng([lat, lng])
L.latLng({lat: ..., lng: ...})
```
Properties: `lat`, `lng`, `alt`
Methods: `equals(latlng, maxMargin?)`, `distanceTo(latlng)` (meters), `wrap()`, `toBounds(sizeInMeters)`

### LatLngBounds
```javascript
L.latLngBounds(corner1, corner2)
L.latLngBounds(latlngs)
```
Methods: `extend(latlng|bounds)`, `pad(ratio)`, `getCenter()`, `getSouthWest()`, `getNorthEast()`, `getNorth()`, `getSouth()`, `getEast()`, `getWest()`, `contains(latlng|bounds)`, `intersects(bounds)`, `overlaps(bounds)`, `equals(bounds)`, `isValid()`, `toBBoxString()`

### Point
```javascript
L.point(x, y, round?)
```
Methods: `add(point)`, `subtract(point)`, `multiplyBy(num)`, `divideBy(num)`, `scaleBy(point)`, `unscaleBy(point)`, `distanceTo(point)`, `equals(point)`, `contains(point)`, `round()`, `floor()`, `ceil()`, `trunc()`

### Bounds (pixel bounds)
```javascript
L.bounds(corner1, corner2)
L.bounds(points)
```
Methods: `extend(point)`, `getCenter()`, `getBottomLeft()`, `getTopRight()`, `getTopLeft()`, `getBottomRight()`, `getSize()`, `contains(point|bounds)`, `intersects(bounds)`, `overlaps(bounds)`, `isValid()`

---

## Events

### Event System (Evented base class)
```javascript
obj.on(type, fn, context?)      // Add listener
obj.on({ type1: fn1, type2: fn2 })  // Multiple listeners
obj.off(type?, fn?, context?)   // Remove listener(s)
obj.once(type, fn, context?)    // Listen once
obj.fire(type, data?)           // Emit event
obj.listens(type, propagate?)   // Check if listening
obj.addEventParent(obj)         // Propagate to parent
obj.removeEventParent(obj)      // Stop propagation
```

### Event Objects

**MouseEvent** (click, dblclick, mousedown, mouseup, mouseover, mouseout, mousemove, contextmenu):
- `latlng` — LatLng of click
- `layerPoint` — Point in layer coordinates
- `containerPoint` — Point in container coordinates
- `originalEvent` — Native DOM event

**KeyboardEvent** (keypress, keydown, keyup):
- `originalEvent` — Native DOM event

**LocationEvent** (locationfound):
- `latlng`, `bounds`, `accuracy`, `altitude`, `altitudeAccuracy`, `heading`, `speed`, `timestamp`

**ErrorEvent** (locationerror):
- `message`, `code`

**LayerEvent** (layeradd, layerremove):
- `layer`

**TileEvent** (tileload, tileerror):
- `tile` (HTMLElement), `coords`

**ResizeEvent** (resize):
- `oldSize`, `newSize` (Point)

**PopupEvent** (popupopen, popupclose):
- `popup`

**TooltipEvent** (tooltipopen, tooltipclose):
- `tooltip`

**DragEndEvent** (dragend):
- `distance` — pixels dragged

**ZoomAnimEvent** (zoomanim):
- `center`, `zoom`, `noUpdate`

### Map Events
`click`, `dblclick`, `mousedown`, `mouseup`, `mousemove`, `mouseover`, `mouseout`, `contextmenu`, `keypress`, `keydown`, `keyup`, `preclick`, `zoom`, `zoomstart`, `zoomend`, `zoomlevelschange`, `move`, `movestart`, `moveend`, `resize`, `viewreset`, `load`, `unload`, `autopanstart`, `popupopen`, `popupclose`, `tooltipopen`, `tooltipclose`, `locationfound`, `locationerror`, `layeradd`, `layerremove`, `baselayerchange`, `overlayadd`, `overlayremove`

---

## Utility Classes

### DomUtil
```javascript
L.DomUtil.get(id)                    // getElementById
L.DomUtil.create(tag, className?, container?)  // createElement
L.DomUtil.addClass(el, name)         // Add CSS class
L.DomUtil.removeClass(el, name)      // Remove CSS class
L.DomUtil.hasClass(el, name)         // Check CSS class
L.DomUtil.setOpacity(el, opacity)    // Set element opacity
L.DomUtil.setTransform(el, offset?, scale?)  // CSS transform
L.DomUtil.setPosition(el, point)     // Set position via transform
L.DomUtil.getPosition(el)            // Get position as Point
L.DomUtil.toFront(el)                // Move to end of parent
L.DomUtil.toBack(el)                 // Move to start of parent
```

### DomEvent
```javascript
L.DomEvent.on(el, types, fn, context?)    // Add DOM listener
L.DomEvent.off(el, types?, fn?, context?) // Remove DOM listener
L.DomEvent.stopPropagation(e)             // Stop event bubbling
L.DomEvent.preventDefault(e)              // Prevent default
L.DomEvent.stop(e)                        // Both of the above
L.DomEvent.disableScrollPropagation(el)   // Block scroll events
L.DomEvent.disableClickPropagation(el)    // Block click events
```

### Browser
Feature detection flags:
```javascript
L.Browser.mobile    // Mobile device
L.Browser.retina    // Retina display
L.Browser.canvas    // Canvas support
L.Browser.svg       // SVG support
L.Browser.touch     // Touch events
L.Browser.pointer   // Pointer events
L.Browser.any3d     // CSS 3D transforms
L.Browser.webgl1    // WebGL 1 support
```

### Util
```javascript
L.Util.extend(dest, src...)           // Object merge
L.Util.bind(fn, ...args)             // Function bind
L.Util.stamp(obj)                     // Unique numeric ID
L.Util.throttle(fn, time, context?)   // Throttle function
L.Util.wrapNum(num, range, includeMax?) // Wrap number in range
L.Util.falseFn()                      // Returns false
L.Util.formatNum(num, precision?)     // Format number
L.Util.template(str, data)           // Simple string template
L.Util.isArray(obj)                   // Array check
L.Util.requestAnimFrame(fn, context?) // requestAnimationFrame wrapper
L.Util.cancelAnimFrame(id)           // Cancel above
L.setOptions(obj, options)           // Merge options with defaults
```

---

## Renderers

### SVG (default)
```javascript
L.svg(options?)
```
Each shape creates a DOM element. Best for small numbers of interactive features.

### Canvas
```javascript
L.canvas(options?)
```
Renders to a single `<canvas>` element. Much faster for large numbers of features (10k+). Set as default:
```javascript
const map = L.map('map', { renderer: L.canvas() });
```
Or per-layer:
```javascript
L.circleMarker(latlng, { renderer: L.canvas() }).addTo(map);
```

Options for both: `padding` (Number, default 0.1), `tolerance` (Number, default 0 — hit detection buffer in px)

---

## CRS

Coordinate Reference Systems:

```javascript
L.CRS.EPSG3857  // Web Mercator (default) — used by Google, OSM, Mapbox
L.CRS.EPSG4326  // WGS 84 — equirectangular projection
L.CRS.EPSG3395  // World Mercator
L.CRS.Simple     // 1:1 pixel mapping — for images, games, floor plans
L.CRS.Base       // Abstract base for custom CRS
```

Usage:
```javascript
const map = L.map('map', { crs: L.CRS.Simple });
```

For other projections, use the **Proj4Leaflet** plugin.

### CRS Methods
```javascript
crs.latLngToPoint(latlng, zoom)  // LatLng to pixel
crs.pointToLatLng(point, zoom)   // Pixel to LatLng
crs.project(latlng)              // LatLng to projected coords
crs.unproject(point)             // Projected coords to LatLng
crs.scale(zoom)                  // Scale factor for zoom
crs.zoom(scale)                  // Zoom for scale factor
crs.getProjectedBounds(zoom)     // Bounds in projected coords
crs.distance(latlng1, latlng2)   // Distance in meters
crs.wrapLatLng(latlng)           // Wrap to valid range
```
