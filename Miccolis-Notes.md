This page is very beta. Just some personal notes to describe how Miccolis can be mapped onto GTFS. 
This page will be deleted or merged into the official documentation.

### How public transport data are stored on OpenStreetMap

Here we describe the convention we followed for mapping public transport data on OpenStreetMap.

### OSM and GTFS

#### Routes = master relations = bus lines 
Master relations correspond to [routes](https://developers.google.com/transit/gtfs/reference#routes_fields)

* route_id = master.id
* route_short_name = master.tags.ref
* route_long_name = master.tags.name
* route_type is always equal to 3
* route_color (optional). Matera routes do not have colors. We are going to choose some random colors for each line.

[Link to the builder](https://github.com/mapourtransit/gtfs-maker/blob/master/builders/routes.js)

Master relations have some member relations.
The common case is when a route has two directions. 

#### shapes = relations member of a master relation = geographical shape of a route


#### trips + services = bus line variants, two way directions




