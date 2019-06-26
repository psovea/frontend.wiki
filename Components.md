![](https://camo.githubusercontent.com/410101d277d2e52a403ba98d203540a8e68138d7/68747470733a2f2f692e696d6775722e636f6d2f4b7a63695641452e6a7067)

***
### Doughnut chart
## Properties
| name | type | description |
| ---- | ---- | ----------- |
| `component` | React component | The component the widget should show | 
| `title` | String | The title of the widget |
| `componentID` | String | The id of the component in the HTML, used for styling purposes |
| `settings` | `[(value -> state) -> settings component]` | List of functions that return a settings component. The given function is then given to the property of the settings component that handle value changes in the settings component. |
| `names` | `{<index>: name:String}` | An object indicating which property the settings at `<index>` component should change. |
| `defaultSettings` | `{name: Any}` | An object indicating the default settings, explained more thoroughly in the next section |
| `settingsTitles` | String | The titles of each settings component |
Given arrays of labels and data displays it in a doughnut chart. The color of the doughnut segments can also be defined by passing an array of colors in array to the color parameter. The labels and data are provided from the parent widget component. Depending on the settings of the widget different data can be provided to the doughnut chart.
***
### Bar chart
Works the same as the doughnut chart. Only the data is displayed with a bar chart except with a doughnut chart.
***
### Map
The map shows a heatmap with the delays of buses, trams and subways. It also shows markers of each station. It's possible to filter on specific transport types or stations, and the time period of which you want to find the delays.
***
### Feed
***
### Table
***