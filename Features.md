As mentioned on the wiki homepage there are two ways of getting Event data into the application, you can either load complete files using the Events menu, or you can Scan files and only load in events that meet a criteria.

## Loaded Events
Loaded events are when complete files are loaded into the application. Once you have loaded files into the application this way you have a couple of options.

### Charting
On the tool bar at the far left is a a Chart icon, clicking this opens up the Chart Dialogue from which you can select a couple of basic options to create a chart.

Once the chart is open you will be presented with a window that contain three tabs.
* Chart - A visual representation of the data. Right clicking on the chart provides some features such as zoom in/out and saving the chart as an image.
* Table - A tabular representation of the data
* Data - A tabular representation of the data. On this tab you can copy the information into your clipboard.

The Window has a menu with three options
* Top - From here you can change the number of elements on the chart
* Style - From here you can change the type of chart
* Source - From here you can change the Event Property of the chart.

Double clicking on a Segment on the chart will open a new window that contains all the events that constituted that segment. On this window you can create another chart from that data in that table.

The chart that is opened is the same chart that appears when you Scan Events and on the Combined window, all the same functionality is available.

### Combined Window
The Combine Window provides four areas of information:
* Transaction Per Section - This shows the TPS of events, you can zoom this chart in/out.
* Events Table - At the bottom left of the window this shows all the events that have been loaded
* Chart - Top Right is a chart, see above for a description of this.
* Detail - At the bottom right is a tabbed area that shows the detail of a event clicked in the Events Table. You have the option to see a cut down table of the event or the original JSON.

### Search Search
To the right of the toolbar is a search area. Typing a word into here and pressing return will bring up a window that contains all the events that contain the typed word somewhere in the event. There is a Chart button on the toolbar to see a chart of the data.

## Scanning
Scanning is where logs files are read and the only events that are loaded into the application are those that match a set criteria, it allows hundreds of files to be quickly scanned, and because not all the Events are loaded into memory it is fast and memory efficient. There are a top of menu options (AWS Service, Top) that use this feature.

### Scan
Under the Scan menu there is a textfield, you can use this to enter a word that you wish to scan files for.