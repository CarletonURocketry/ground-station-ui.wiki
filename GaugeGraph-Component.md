# React Echarts Gauge Graph 

#### Uses the ReactEcharts library to create gauge meter components by passing the following parameters:
1. `x_cb`: passes the array of 10 x values from the WebSocket 
2. `y_cb`: passes the array of 10 y values from the WebSocket
3. `unit': passes the unit of the y-axis 
4. `min`: passes the min for the gauge graph 
5. `max`: passes the max for the gauge graph
6. `colour1`: passes the start colour for the gradient of the inner gauge line
7. `colour2`: passes the end colour for the gradient of the inner gauge line
8. `className`: passes the className so that it allows the chart to be integrated into the masonry layout of the className so it will have consistent styling

#### This component will return the Echarts graph component with the specific options that are detailed inside the default function.   
