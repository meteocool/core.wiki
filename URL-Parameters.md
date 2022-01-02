# meteocoool.com URL Parameters

Use these HTTP GET parameters to customize the appearance and functionality of the main website. Useful for status displays/dashboards etc. The list might be incomplete.

| Parameter | Functionality | Possible Values |
|---|---|---|
| `latLonZ` | Center the map viewport on a EPSG:4326 coordinate (latitude/longitude), and a zoom level (float value between 1 and 20), separated by a comma | `51.0,11.0,6.0` (default), any other |
| `logo` | Toggle display of the meteocool logo on the top left | `full` (default), `no`  |
| `layerswitcher` | Toggle display of the meteocool layer switcher on the top right | `yes` (default), `no`  |
| `toolbar` | Toggle display of the bottom toolbar (including playback controls) | `yes` (default), `no`  |
| `share_lang` | Set the native page language (i.e. not determined by JS at runtime); only relevant for URLs shared on e.g. social media | `en` (default), `de` | 