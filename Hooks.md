# useStorage

Fetches x and y data from historical telemetry data in local storage.

**Parameters:**
- x_cb (function): Callback function that takes an array of telemetry packets as input and maps it to an array of data points to be returned.
- y_cb (function): Callback function that takes an array of telemetry packets as input and maps it to an array of data points to be returned.

**Returns:** An array of X data points and an array of Y data points, both as React state variables.

## Examples
Here is an example x_callback function for mapping packets to mission times, where data is an array of historical telemetry packets and packet is an individual element of that array:
```JavaScript
const get_x = (data) => {
  return data.map((packet) => packet.altitude.mission_time);
};
```

# useWebsocket

Connects to a websocket and receives incoming data, attempting auto reconnect whenever the connection is broken.

**Parameters:**
- websocket_address (string): The URL address where the websocket is located.

**Returns:** The latest data received from the websocket as JSON stored in a React state variable, as well as a reference to the websocket object.

# useKey

Calls a callback when a specific key combination is pressed.

**Parameters:**
- key (string): The JavaScript keycode for the main key used in the combination
- modifier (string): The name of the modifier key used in the combination (alt, shift or ctrl)
- callback (function): The callback function, taking an event as a parameter, to be executed when the combination is pressed

**Returns:** Nothing.