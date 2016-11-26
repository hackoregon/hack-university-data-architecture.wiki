### Overview
A fundamental component of Hack Oregon has been the use of geospatial information to display, and in many cases aggregate data.  As we define a new technical architecture, it is essential that we include GIS in our planning, and ensure that our dataflow and technology stack allows for seamless integration of new and existing GIS data.  This is particularly important given the relative paucity of GIS expertise (as noted by Cat) on the current teams, and the divide between the open source and the industry standard ESRI GIS capacity and users.  Some issues to explore and consider include (but are not limited to):
* What are the best tools for processing GIS data?  QGIS? GRASS? ESRI?
* What are the best tools for serving GIS data? POSTGIS? Others?
* How do we manage GIS data from project to project (and across projects)?  
* What is the value in going beyond simple overlays and summary statistics to more advanced GIS analyses? 
* How do we handle GIS data as we move to a cloud based architecture?
* What are the most useful libraries/packages for manipulating GIS data? 
* How can we efficiently onboard new volunteers with respect to GIS analyses and visualization?
* How can we efficiently integrate GIS into dashboards and other visualizations?

### Current tasks
* Installing and exploring QGIS, PostGres & POSTGIS
* Beginning composition of a Hack Oregon Basemap

### Info needed from other team members
* What kind of GIS data do you need for your project?
* Are you planning spatial analytics? Static or on the fly?
* Which teams (if any) have GIS expertise?
* What does the UI group need to generate geospatial visualizations?  Are shapefiles embedded in PostGIS enough?  



