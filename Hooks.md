# useStorage

Fetches x and y data from historical telemetry data in local storage.

**Parameters:**
- `x_cb` (function) Callback function that takes an array of telemetry packets as input and maps it to an array of data points to be returned.
- `y_cb` (function) Callback function that takes an array of telemetry packets as input and maps it to an array of data points to be returned.

**Returns:** An array of X data points and an array of Y data points, both as React state variables.

## Examples
Here is an example x callback function for mapping packets to mission times. `data` is a JSON object structured the same way as the [websocket JSON](https://github.com/CarletonURocketry/ground-station/blob/main/static/websocket.json), except each sub-key contains an array of packets. It is this array of packets that are mapped to new arrays of specific values.
```JavaScript
const get_x = (data) => {
  return data.altitude.map((packet) => packet.mission_time);
};
```

# useWebsocket

Connects to the backend websocket for ground station data reception. Attempts auto reconnect every 2 seconds, logging connection status to the console. All telemetry data received is written to local storage.

**Parameters:**
- `websocket_address` (string) The URL address where the websocket is located
- `debug` (boolean) Triggers debug mode where all data received from the websocket is logged to the console

**Returns:** A React reference object containing the latest WebSocket instance, and a state variable containing the status packet received from the backend

# useKey

Calls a custom callback function when a specific key combination is pressed.

**Parameters:**
- `key` (string) The JavaScript keycode for the main key used in the combination
- `modifier` (string) The name of the modifier key used in the combination (alt, shift, ctrl or null)
- `callback` (function) The callback function, taking an event as a parameter, to be executed when the combination is pressed

**Returns:** Nothing