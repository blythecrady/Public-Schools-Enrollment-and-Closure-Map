# Public Schools: Enrollment and Closure by County, 2014-2024

by Blythe Crady  
Published December 2026



## About This Map

This map shows how the number of public schools and their enrollment has changed from 2014 - 2024, symbolized at the county level. This is important because school closures can have a big impact on local communities, and declining enrollment puts financial strain on school districts, creating an incentive to close them. This map was inspired by the AP News article ["School closures are accelerating in US, but more financial pain lies ahead"](https://apnews.com/article/education-school-closures-16c5cc6be682d7ce3d2e5eb056fb65c9), written by Neal Morton.

#### The map features four layers smybolized at the county level

* Net change in number of schools
* Share of schools closed
* enrollment change
* change in students per school

#### Data Sources

- School directory and enrollment: NCES Common Core of Data, 2014-15 and 2024-25
- School locations: NCES EDGE
- County boundaries: U.S. Census Bureau cartographic boundary files
- Basemap: Esri World Dark Gray Canvas

#### How This Map Was Made

1. Collected data from the listed sources
2. Used ArcGIS Pro to join school files by NCES ID and place schools in counties by location
3. Used ArcGIS Pro to calculate openings, closures, net change, enrollment change and students per school by county
4. Exported the counties to GeoJSON
5. Built the web map with HTML, CSS and JavaScript using Leaflet

## Limitations

Schools that have been renumbered would count as a closure and an opening, which skews the data for the percentage of schools closed layer. Adult education and online schools are excluded from the dataset.
