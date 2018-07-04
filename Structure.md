All publications are built around a common scene-based approach, where a scene is a combination of a map view with associated text and media.  Users navigate through scenes in a variety of ways based on the type of publication (e.g., scrolling, up/down arrows on the keyboard, choosing a quiz answer, etc.).  Scenes are defined through a combination of HTML markup and JavaScript objects.

## HTML

Each scene is represented by a `section` element:

```html
<section id="introduction" class="scene" data-scene-id="place0">
```

The `data-scene-id` attribute is a reference to the `id` property of the associated scene defined in JavaScript.  The HTML markup within each `section` object consists of the article or photo essay text along with associated images. You can specify pointers to referenced places in each scene in the text using a special anchor `a` element, like so:

```html
<a class="location" data-layer-id="someplace">Some Place</a>
```
The `data-layer-id` attribute is a reference to the associated feature in a given scene.

Specify images using a `div` element with `figure` and optionally `contain` classes:

```html
<div id="figure1" class="figure" style="background-image:url(img/figure1.jpg);"></div>
```

The default `figure` class sets the `background-size` to `cover`, while adding a `contain` class sets the `background-size` to `contain`.

Add an image caption using a `div` element with a `caption` class:

```html
<div class="caption">Figure 1: Some Figure</div>
```

## JavaScript

```javascript
var scenes = {
     "features": [
     // A collection of JSON/GeoJSON objects that represent geographic features that will
     // be displayed on the map (optional)
     ],
     "scenes": [
     // An array of scene objects that defines the map view
     ]
};
```

Scenes are represented using a combination of the `features` and `scenes` properties.  `features` is a collection of geographic features that you intend to reference and reuse throughout the scenes defined in the `scenes` property.

### Features

Each feature is a generalized JSON representation that is designed to handle multiple types of geographic data.  The `type` attribute defines the type of data contained in the associated `data` element.  In most cases, this will be `geojson`, but other formats are supported.  The `id` attribute is a unique identifier that allows the feature to be referenced in each scene.

```javascript
{
	"id": "sorvaranger",
	"type": "geojson",
	"data": {
		"type": "Feature",
		"geometry": {
			"type": "Point",
			"coordinates": [30.041667, 69.728611]
		},
		"properties": {
			"name": "Sor Varanger"
		}
	}
}
```
### Scenes

Each scene object describes the appearance of the map.  
```javascript
{
	"id": "place0",
	"layers": [{
			"idRef": "sorvaranger",
			"style": {
				noClip: true,
				color: '#000',
				weight: 1,
				fillOpacity: 0.2,
				fillPattern: {
					url: 'img/Flag_of_Finland.svg.png',
					pattern: {
						width: '100px',
						height: '61px',
						patternUnits: 'userSpaceOnUse'
					},
					image: {
						width: '100px',
						height: '61px'
					}
				}
			}
		},
		{
			"id": "someplace",
			"type": "geojson",
			"data": {
				"type": "Feature",
				"geometry": {
					"type": "Point",
					"coordinates": [0, 0]
				},
				"properties": {
					"name": "Some Place"
				}
			}
		}
	],
	"zoom": 6,
	"bounds": {
		"sorvaranger": true,
		"someplace": true
	},
	"baseLayer": [{
		"type": "esri-basemap",
		"url": "Imagery",
		"options": {
			"detectRetina": true,
			"imagerySet": "AerialWithLabels",

		}

	}],
	"style": {
		"filter": "hue-rotate(190deg) contrast(100%) invert(100%) brightness(60%)",
		"opacity": 0.6,
		"background": "#B0BDCE"
	}
}
```

`layers` is the array of vector features or raster/vector layers to display in the given scene.  In terms of features, this can mean referencing an existing feature in the `features` collection, or defining new features that are specific to a scene.

`baseLayer` represents one or more background map layers to be loaded for the given scene.  These are typically Web Map Service (WMS), Tiled Map Service (TMS), or ArcGIS layers.  See [Map layers](Map layers) for more details.

`zoom` is the maximum zoom to be used when the user navigates to the given scene.

`bounds` is optional and defines a specific bounds to show for the given scene.  This is based on specifying feature ids that represent the extent of the bounds.  This is useful in cases where you want to show certain features (e.g. a country polygon), but want the scene to focus on specific features.  The default behavior if `bounds` is not specified is to get the extent of all features in the `layers` array and fit the map to those bounds.
 
`style` allows you define specific style attributes for the background map.  These include adding CSS filters, adjusting the map tile opacity, and providing a CSS background, which can include background colors or background images.

[Feature Articles and Photo Essays](Article Structure)

[Geo Quizzes](Quiz Structure)