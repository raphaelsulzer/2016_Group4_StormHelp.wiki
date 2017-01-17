The data is mainly visualised in two ways: maps and tables. The map shows all the permanent and temporary data. It includes a basemap of the area, a heatmap visualising possible dangerous areas, a road network and the point layers of the obstacles, emergencies, hospitals and storm shelters. Because of the small screen of a mobile application there is no overview of all the layers or a legend included. This means the visualised data has to be self-explanatory in some cases.

The heatmap is created by the [heatmap plugin](http://docs.qgis.org/2.2/en/docs/user_manual/plugins/plugins_heatmap.html) for QGIS. The colours are chosen to go from red (high density of trees) to green (low density of trees) to naturally support the message of dangerous areas. Additionally,  when starting up the application a message informs the user about the danger of red marked areas. The current locations is visualised with a yellow dot, that is consistent through the application. Additionally, a yellow label explains the location. Self set destinations for the routing are visualised by a red dot.

![](https://picload.org/image/rorcwpiw/blo.png)

The point layers are connected to the user interface by using the same symbols in map and graphical user interface. Again, colours are consistently used through the whole application, even when adding new features. This provides a clearly visible distinction between the features at every state of the application.

![](https://picload.org/image/rorcwpig/blo.png)

Furthermore, the point layers are visualised in tables to provide a quick overview of a specific type of interest points. The tables shows the important information of the features in big rows. The features are ordered according to the distance from the current location. 

![](https://picload.org/image/roriggci/blo.png)

A generated route is visualised by a blue buffer. Due to the fact that a route is always calculated from and to the centroid of a road (see analysis component), it can sometimes occur that there is a gap between the location/destination point and start/end point of the route. In future implementations this should be fixed in the analysis component. Still existing gaps can then be closed, e.g. by adding a dotted line. Besides the information that the map provides about the course of the route a label with approximate time and length of the route is shown. This is important information for the user, before he would start a journey.

![](https://picload.org/image/rorigrgr/blo.png)

The user interface is kept in a simple design with as little distractions as possible. However, in the current implementation the layout might change due to different operating systems or screen resolutions.