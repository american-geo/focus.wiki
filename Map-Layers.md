The `baseLayer` property of each scene defines the background map layer(s) that are used in that scene.  `baseLayer` can be a single object or an array with multiple objects, where the structure of each object follows the form:

```javascript
{
  "type": "wmts",
  "url": "//map1{s}.vis.earthdata.nasa.gov/wmts-webmerc/{layer}/default/{time}/{tileMatrixSet}/{z}/{y}/{x}.jpg",
  "params": {
    "layer": "MODIS_Terra_CorrectedReflectance_TrueColor",
    "maxNativeZoom": 9,
    "tileMatrixSet": "GoogleMapsCompatible_Level9",
    "time": "2016-12-10",
    "detectRetina": true,
    "subdomains": "abc",
    "noWrap": true,
    "continuousWorld": true,
    "crs": L.CRS.EPSG3857,
    "attribution": "We acknowledge the use of imagery provided by services from the Global Imagery Browse Services (GIBS), operated by the NASA/GSFC/Earth Science Data and Information System (ESDIS, https://earthdata.nasa.gov) with funding provided by NASA/HQ."
  }
}
```

`type` can be one of:

* wms:  Open Geospatial Consortium (OGC) Web Map Service (WMS)
* wmts:  OGC-compliant Web Map Tile Service (WMTS)
* tile:  Tiled Map Server (TMS) that follows the x, y, z tile format
* esri-basemap:  An ESRI basemap layer

## Map Services

### WMTS

NASA provides an awesome tool called [WorldView](https://worldview.earthdata.nasa.gov/) that allows you to view WMTS layers provided from various NASA satellites.  In general, these layers are great for showing good high level views (max zoom 8 or 9) or views at specific points in time.  You will need to play around with the time slider in order to find imagery that is not cloud covered or that suits your general needs.

### WMS

### Tile Servers

#### CartoDB Layers
`https://cartodb-basemaps-{s}.global.ssl.fastly.net/{style}/{z}/{x}/{y}.png`

`style` options are outlined [here](https://carto.com/location-data-services/basemaps/) (e.g., light_all).

#### Stamen Layers
Options are outlined [here](http://maps.stamen.com/#toner-lite/12/37.7706/-122.3782)

### ESRI Basemaps

```javascript
{
  "type": "esri-basemap",
  "url": "NationalGeographic",
  "options": {
     "detectRetina": true
  }
}
```
URL values are outlined [here](https://esri.github.io/esri-leaflet/api-reference/layers/basemap-layer.html)

