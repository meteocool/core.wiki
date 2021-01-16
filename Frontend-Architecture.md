# Frontend "Architecture"

Two main components: reflectivity layer + forecast layer(s). Both datasources are processed asynchronously, but a forecast always belongs to a reflectivity layer. This can be expressed as a FSM:

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c8df6dac-3db6-4b37-a76c-d85cfe6038c7/frontend-fsm.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c8df6dac-3db6-4b37-a76c-d85cfe6038c7/frontend-fsm.png)

[Edit on draw.io](https://app.diagrams.net/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=frontend-fsm.drawio#R7VnbctsgEP0aPzYj0NWPiXObTpvJ1J1p80gkbDHBQoOwLffriyx0Q7Itp3KSevLigQWW1e7ZA4tH5mSR3nEUh99ZgOkIGkE6Mq9HEI4dKH8zwSYX2JaTC%2BacBLkIVIIp%2BYOV0FDSJQlw0pgoGKOCxE2hz6II%2B6IhQ5yzdXPajNHmrjGa45Zg6iPalv4igQhzqWcblfwek3lY7AwMNbJAxWQlSEIUsHVNZN6MzAlnTOStRTrBNPNd4Zd83e2O0dIwjiPRZ8ELfkjNMX%2F8GeNvcbiyv96toy9KywrRpfrgEXSo1HcVkJVszrPmPVrhQiz110Y6Jv%2FAMyoDQVZEbHovQlHQe%2B4t49hHiSiGnrk%2BWVex9b7YFCGVbpHokZ2rdUgEnsbIz0bWEr9SFooFlT2QWZXEOaRmJMVBqWqFucDpziiAMrYyJzBbYMGlIwy1wIR2vmRTAEb11xW6xgoxYQ1YhQwpPM9LzVXIZUNF%2FQgEwBYC8nAbzUB%2BJB%2FalvGxfGh2ZJHusCi4zOhI9nyKkoT4TT%2FhlIjftfaTbBuqfZ3WO5uiE0nTf9c7T%2FVOtWjbK1blhuGgxXqa86XxbMl9fJg7BOJzLA4hrB3MWrDsjmAVMo4pkiBsmtsVQbXDIyPyQ0qsWEYTKybQQJB%2FplpVp09dkd1UBB1NUe6HlqItoMrPfj3G7BbGHvC6labGM%2FblVklm1woRip4lAHUsyswTTfQlgrMXPGGUcSmJWJRl9oxQqokQJfMog7AEC5byqyyPiTwtL9XAggQB3UULnC2jICOBGhL%2FiQgsYDVi4lktHgCwA1t66AYjAmc4IjAu7BoVgL1UMGBSn0ey2l7zlIWG3StZZWTQpjYtziYkuw22XY0UTGOvXY6xd75s5BYMyhzuJ3O0rxDaNQxabj%2Fq0BE5GHV4A1JHb%2BIo7xCgfocAb3eHgD3vEDui%2BZ%2FR0nvfIQq795d7VYHVzQm9iqyzYQoLaMWG7bSZwuoAn3UqpgC9ivapIFtVScgyss%2FePfpW2Lx5MBxTnM%2FOqjgv8%2FO9CkvQrs4%2FE%2FZAEOHY1O5%2B7aO9K4iny9cBnweOqQqqB4J80Qd%2BIgCf5%2Fsg57t1mktkhbqjnqIq2L0B0npD7X2R5l1Az4IukAWH5UDQpCpggQsX2C70XFmgmK7nvg6HttPUMz5ql4FqY6jVxqaqwXcZrc8HzhvUxqD9rHbwP419h%2BzR952zOXZB69gFpzp2Zbf62yxHQvXfo3nzFw%3D%3D)

On initial pageload, the FSM is initialized to one of the three states through a query to `/api/reflectivity/.` All future transitions are done thorugh re-initialization or using socket.io.

## SocketIO Events

XXX write docs

## API Level

Certain behaviour is controlled through the API-Level supplied in the URL query parameters. iOS compatbility is enabled through `?mobile=ios3` and Android compatbility is enabled through `?mobile=android2`. This behaviour is implemented through DeviceDetect.js.

## JavaScript API

### Basic Interaction

- When entering foreground (when the app has been suspended, but not terminated), it's necessary for clients to execute `window.manualTileUpdateFn()` to refresh the map.
- As soon as new location updates are provided to the App, they need to be injected into the webview with `window.injectLocation(lat, lon, accuracy, zoom)`. zoom is a boolean parameter that controls whether or not the map view should move and zoom to the injected location. accuracy is the location accuracy in meters (usually provided along with lat/lon by the OS)

### Playback Interaction

- `window.downloadForecast(cb)` downloads the currently available forecast tiles. It accepts an optional callback that is executed as soon as the download has finished.
- `window.playForecast()` will automatically play a previously downloaded forecast. Must only be called after the download is finished.
- `window.setForecastLayer(n)` switches to a forecast frame (0 = 5 min, 1 = 10 min, 2 = 15 min, etc). Currently supports 8 frames.

### Settings

The frontend exposes a settings interface that can be written to using `window.injectSettings()`. It's supposed to be the main method of communication between Apps and the map view. Settings are stored persistently in the browser's (or webview's) LocalStorage. A list of key/value pairs is passed to `injectSetting()` like in this example: `window.injectSettings({"mapRotation": false});`

A possibly incomplete list of settings (check out index.js for more):

- `mapRotation` controls whether the map can be rotated with two fingers
- `proMode` not yet implemented, will switch between a noob and pro view automatically
- `layerLightning` controlls whether or not the lightning layer is active
- `layerMesocyclones` controlls whether or not the mesocyclone layer is active
- `darkMode` use a dark base map