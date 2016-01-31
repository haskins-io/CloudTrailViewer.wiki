#Features
CloudTrail Viewer provides the following feature to help you read and analyse the loaded CloudTrial logs. Clicking the Question Mark at the top right of the application will bring up a help window for the selected feature.

##Table View
The table view is a primary component of the application and it features heavily in the functionality of the majority of other features. The top feature Feature contains all load Events in chronological order the earliest being at the top of the table and the latest being at the bottom.

You can change the columns that you wish to display by right clicking on the table header and selecting the required columns from the list. You can also change the order of the columns.

Above the table is a filter box where you can filter the visible rows in the table. To the right of the filter bar are two buttons the first button exports the visible columns of the rows in CSV format, the second button sides the Side Bar.

###Side Bar
Clicking a row in the table will display the side bar. The Side Bar consists of three parts
* Tree View : The CloudTrial Event selected will be displayed in a Tree Format
* JSON View : The CloudTrial Event selected is shown in it's original JSON format. Additional fields used by the application such as City are also shown.
* Chart View : The chart view shows a visual representation of the Top X loaded events as either a Bar or Pie chart. Using the menus you can change what the chart display.

**For all the following Feature clicking on a component on the screen will display a Table View with just the values associated with that component displayed.**

##Overview Feature
The Overview Feature is the starting point for the application. It shows statistics of the Events load broken down into AWS Services.

Each component comprises of:
* The AWS Service name
* The number of API calls made on your behalf by AWS. This is the left side in blue
* The number of API calls made by your Users/Groups/Roles. This is the right side in Green.
* Each of the above components also show the Peak number of API calls made Per Second, Per Minutes and Per Hour.
* Lastly the number at the bottom shows the total number of API calls made for that service.

##Invokers Feature
The Invokers feature (it's the icon that looks like a person) shows all API calls broken down into those executed by Users and those executed by Roles.

##Error Feature
The Error Feature table shows only those events that have been reported by the AWS API as having an Error. Each component shows the name of the error and the number of times it was triggered.

##Security Feature
The Security Feature shows only Events that are considered to be a Security Risk. As different users might have different views on what constitutes a security risk this Feature is user configurable using the Preferences.

##Resources Feature
The Resources Feature shows API calls that are to do with Creating, Modifying or Deleting of AWS Resources. Like the Security Feature what API calls this feature will handled is user configurable in the Preferences.

##GeoData Feature
The GeoData view groups all API calls by the Geographical location from which they were made. It only handles those API calls that have a sourceIpAddress that is a valid IP address. The IP addresses is resolved to a city and the components shown on the section will show the name of the City and the number of API calls made from that location.

_Note_ : The application uses a free database provided by MaxMind to resolve IPs to Citys. This lite version of their database is not guaranteed to be 100% accurate.

You can see all the API calls on a Map by clicking the Map icon of the top right of this feature.

##Metrics Feature
The Metrics Feature plots all API calls on a time series chart. By default all the services are shown on the chart, but you can click individual services above the chart to only shown the metrics for that service.

Clicking on the chart and dragging right will zoom the chart to that range, while clicking and dragging left will zoom out again. Clicking on a datapoint will show a Table View