![](https://camo.githubusercontent.com/410101d277d2e52a403ba98d203540a8e68138d7/68747470733a2f2f692e696d6775722e636f6d2f4b7a63695641452e6a7067)

***
### Doughnut chart
| name | type | description |
| ---- | ---- | ----------- |
| `labels` | [string] | The labels of the data, provided by widget | 
| `data` | [int] | The data shown in the chart, also provided by widget. data and labels should be of the same size. |
| `backgroundColor` | [string] | The colors of the doughnut chart pieces. |
| `hoverBackgroundColor` | [string] | The colors of the doughnut chart pieces when hovered over. |
***
### Bar chart
| name | type | description |
| ---- | ---- | ----------- |
| `labels` | [string] | The labels of the data, provided by widget | 
| `data` | [int] | The data shown in the chart, also provided by widget. data and labels should be of the same size. |
| `backgroundColor` | string | The color of the bar. |
| `borderColor` | string | The color of the bar border. |
| `borderWidth` | int | The width of the bar border. |
| `hoverBackgroundColor` | string | The color of the bar when hovered over. |
| `hoverBorderColor` | string | The color of the bar border when hovered over. |
***
### Map
The map shows a heatmap with the delays of buses, trams and subways. It also shows markers of each station. It's possible to filter on specific transport types or stations, and the time period of which you want to find the delays.
***
### Feed
The Feed component shows a live feed of all incoming delays, where the delay is larger than 3 minutes.
***
### Table
There are two table widgets. One table shows the average delay per vehicle per stop and one table shows the total average delay per stop in one line.
| name | type | description |
| ---- | ---- | ----------- |
|  a    | b | c |
***