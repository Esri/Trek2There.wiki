Trek2There is capable of integrating with other apps using a custom URL scheme. A URL scheme can be used in a web browser to open apps on your desktop or device, or from within another app. ArcGIS apps that can be opened with a URL scheme include Survey123, Collector,and Navigator.

To understand the structure of the URL, the following sections describe how to construct a URL that opens Trek2There from a web browser and how to open Trek2There from within Survey123.

**Link to Trek2There from other apps**

You can create a URL to open Trek2There that can be embedded into your own native or web app. The same URL can also be entered into a web browser for testing.

1. Type ```arcgis-trek2there://``` into your browser. This will automatically open Trek2There (or prompt you to do so). 

2. Add coordinates to the URL, defining a location for a geopoint question in the survey. To do this, type ```&stop=,``` and then type the coordinates. Type the coordinates latitude then longitude in decimal degrees, separated by a single comma. Your URL should look similar to the following:
```arcgis-trek2there://?stop=37.8199,-122.4783```

3. If once you arrive at your destination, you want to be able to return to the refering app, be sure to include a call back to the originating app. You can also define the text the user will see when they finish using Trek2There. In the following example, the link will take the user back to Survey123.
```<a href="arcgis-trek2there://?stop=34.057419, -117.182646&callbackprompt=Survey123&callback=arcgis-survey123://">Launch Trek2There</a>```

For more information see information on custom URL schemes for other Esri apps.
 - [Navigator](https://github.com/esri/navigator-integration) 
 - [Collector](https://github.com/esri/collector-integration)
 - [Survey123](http://docdev.arcgis.com/en/survey123/desktop/create-surveys/integratewithotherapps.htm)