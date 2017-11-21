## Overview

The Network Site configures its map, region, subregion, stats, and partner-modal link settings via its [config.json file](https://github.com/CoastalResilienceNetwork/tnc-network-site/blob/develop/src/config.json).

### `config.json` options

#### initialMapCenter

An array of coordinates to set the initial map center.

*Example*

```json
"initialMapCenter": [15.00, -3.00]
```

#### initialMapZoom

A number to set the map's initial zoom level. 

To ensure tiles display correctly, the zoom level should be within the range of `baseMapTilesMinZoom` and `baseMapTilesMaxZoom`.

*Example*

```json
"initialMapZoom": 2
```

#### baseMapTilesMinZoom

A number to set the minimum zoom level for the basemap tiles.

*Example*

```json
"baseMapTilesMinZoom": 0
```

#### baseMapTilesMaxZoom

A number to set the maximum zoom level for the basemap tiles:

*Example*

```json
"baseMapTilesMaxZoom": 18
```

#### baseMapTilesUrl

A string representing the url for an ArcGIS MapServer used as a [TiledMapLayer](https://esri.github.io/esri-leaflet/api-reference/layers/tiled-map-layer.html).

*Example*

```json
"baseMapTilesUrl": "https://server.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/{z}/{y}/{x}"
```

#### baseMapTilesAttribution

A string which sets the attribution displayed for the basemap tile layer.

*Example*

```json
"baseMapTilesAttribution": "Tiles &copy; Esri &mdash; Esri, DeLorme, NAVTEQ, TomTom, Intermap, iPC, USGS, FAO, NPS, NRCAN, GeoBase, Kadaster NL, Ordnance Survey, Esri Japan, METI, Esri China (Hong Kong), and the GIS User Community"
```

#### regionLayerUrl

A string representing an ArcGIS MapServer url to be used as the region layer's overlay as a [DynamicMapLayer](https://esri.github.io/esri-leaflet/api-reference/layers/dynamic-map-layer.html).

*Example*

```json
"regionLayerUrl": "http://services.coastalresilience.org:6080/arcgis/rest/services/Network/Sites/MapServer"
```

#### regionLayerOpacity

A number between 0 and 1 setting the opacity for the region layer.

*Example*

```json
"regionLayerOpacity": 0.8
```

#### regionList

An array of region objects which configures the regions listed in the sidebar and displayed on the map.

Each region object is defined with the following properties:

| property | type | description |
| --- | --- | --- |
| `title` | string | A string designating the region's title. |
| `description` | string | A string used as the region's description. |
| `image` | string | A string designating the filename for the region's image in [assets/images/locations](https://github.com/CoastalResilienceNetwork/tnc-network-site/tree/develop/src/assets/images/locations). |
| `mapCenter` | array | An array of coordinates used as the region's map center. |
| `mapZoom` | number | A number which sets the region's map zoom level, set within the range of the config's `baseMapTilesMinZoom` and `baseMapTilesMaxZoom`. |
| `subregions` | array | An array of subregion objects which configure the region sidebar's subregion items. |

Each subregion object is defined with the following properties:

| property | type | description |
| --- | --- | --- |
| `title` | string | A string used as the subregion's title. |
| `description` | string | A string used as the subregion's description. |
| `image` | string | A string designating the filename for the subregion's image in [assets/images/locations](https://github.com/CoastalResilienceNetwork/tnc-network-site/tree/develop/src/assets/images/locations). |
| `mapUrl` | string | A string used as the link to the subregion site. |
| `mapCenter` | array | An array of coordinates which plots the subregion's center as a marker on the Network Site map. |
| `mapZoom` | number | A number that defines which zoom level the map will zoom to when the subregion is selected. |

*Example*

```json
"regionList": [
    {
        "title": "Australia",
        "description": "The nation’s high level of biodiversity classifies it as one of 17 of the ‘megadiversity’ countries in the world, holding roughly two thirds of the world’s biodiversity. Climate adaptation strategies in Australia focus largely on coastal habitat restoration.",
        "image": "australia.svg",
        "mapCenter": [-30.00, 130.00],
        "mapZoom": 4,
        "subregions": [
            {
                "title": "Victoria",
                "description": "The temperate southern coast of Australia is home to hundreds of bays and estuaries containing important habitats like shellfish reefs, mangrove forests, seagrass beds and saltmarshes. The Nature Conservancy Australia is working to repair these coastal habitats and restore their critical natural services with a current focus on shellfish reef restoration.",
                "image": "victoria-australia.svg",
                "mapUrl": "http://coastalresilience.org/project/victoria-australia/",
                "mapCenter": [-37.81, 144.96],
                "mapZoom": 7,
            },
            {
                "title": "Western Australia",
                "description": "Restoration of marine habitats in the Peel region of Western Australia begins with outreach and data collection in order to visualize and prioritize efforts to protect valuable mangroves, salt marches, seagrasses, and shellfish reefs. This project in the Peel-Harvey estuary launches in March, 2018, with a series of workshops on different approaches to restore these marine habitats.",
                "image": "western-australia.svg",
                "mapUrl": "http://coastalresilience.org/project/western-australia/",
                "mapCenter": [-31.95, 115.86],
                "mapZoom": 7,
            }
        ]
    }
]
```

#### statsList

An array of stats objects which configures the stats slideout displayed on initially loading the site. Only the first three items in the array will be displayed. (If fewer than three items are configured, the app will generate up to three placeholders for the missing elements.)

Each stats object has the following properties:

| property | type | description |
| --- | --- | --- |
| `label` | string | A string used as the stat element's top label. |
| `stat` | number | A number displayed as the stat element's number. |
| `secondaryLabel` | string | A string used as a subscript beneath the stat's element's number. |
| `description` | string | A string to describe the stat. |

*Example*

```json
"statsList": [
    {
        "label": "Engagement",
        "stat": 100,
        "secondaryLabel": "Communities",
        "description": "across 11 countries trained in Coastal Resilience planning & action"
    },
    {
        "label": "Awareness",
        "stat": 90,
        "secondaryLabel": "Publications",
        "description": "making the case for nature–based solutions that reduce risk"
    },
    {
        "label": "Action",
        "stat": 25,
        "secondaryLabel": "Restoration or Conservation",
        "description": "projects implemented using our decision support tools"
    }
]
```

#### partnerModalLinks

An array of objects used to configure the links and images on the partners modal.

| property | type | description |
| --- | --- | --- |
| `partner` | string | A string representing the partner's name. |
| `url` | string | A string representing the partner's url. |
| `image` | string | A string representing the partner's image filename in [`src/assets/images/partners`](https://github.com/CoastalResilienceNetwork/tnc-network-site/tree/develop/src/assets/images/partners) |

*Example*

```json
"partnerModalLinks": [
    {
        "partner": "Azavea",
        "url": "https://www.azavea.com/",
        "image": "azavea-logo.png"
    },
    {
        "partner": "The Nature Conservancy",
        "url": "https://www.nature.org/",
        "image": "TNCLogoPrimary_RGB2.jpg"
    }
]
```
