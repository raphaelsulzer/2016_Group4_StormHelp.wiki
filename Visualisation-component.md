The data is mainly visualised in two ways: maps and tables. The map shows all the permanent and temporary data. It includes a basemap of the area, a heatmap visualising possible dangerous areas, a road network and the point layers of the obstacles, emergencies, hospitals and storm shelters. Because of the small screen of a mobile application there is no overview of all the layers or a legend included. This means the visualised data has to be self-explanatory in some cases.

The heatmap is created by the heatmap plugin [heatmap plugin](http://docs.qgis.org/2.2/en/docs/user_manual/plugins/plugins_heatmap.html) for QGIS. The colours are chosen to go from red (high density of trees) to green (low density of trees) to naturally support the message of dangerous areas. Additionally,  when starting up the application a message informs the user about the danger of red marked areas. The current locations is visualised with a yellow dot, that is consistent through the application. Additionally, a yellow label explains the location.

![](https://picload.org/image/rorcwpiw/blo.png)

The point layers are connected to the user interface by using the same symbols in map and GUI. Again, colours are consistently used through the whole application, even when adding new features. This provides a clearly visible distinction between the features at every state of the application.

![](https://picload.org/image/rorcwpig/blo.png)

Furthermore, the point layers are visualised in tables to provide a quick overview of a specific type of a point of interest. The tables shows the important information of the features in big rows. The features are ordered according to the distance from the current location. 



Describe the rationale behind the choice of visualisation techniques for the given scenario.

User interface is kept simple with no distractions.



Describe in specific terms the visualisation component of the SDSS:

visualisation elements (maps and/or charts)
-maps, routes (with info), tables

design characteristics of individual elements
-simple design
functions created for data visualisation
-route length
other packages and functions used for data visualisation (if any)