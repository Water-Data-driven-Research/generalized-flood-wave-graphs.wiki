# Brainstorming
## Data loading
What to load:

- station time series (TBD which stations)
- null points
- geographical coordinates of the stations
- reg-number of each station
- connections between rivers (explained in the next subsection, [here](https://github.com/Water-Data-driven-Research/generalized-flood-wave-graphs/wiki/Implementation#connection-between-the-rivers))

Not that important but we can work with it:

- thresholds between low and high water levels for each station

## Building the graphs

### Stations

First, we create the theoretical stations (a dictionary) from the meta data:

`'station_reg_number': \{`

    'river_name': river_name,
    'station_name': station_name,
    'latitude': latitude,
    'longitude': longitude,
    'height': height_above_the_Baltic_Sea

`\}`

### Connection between the rivers

We need a file (possibly a json) which lists the connections between the rivers in the following way. Given a river R, we might have to add one or two stations to it in order to get its completed version. We can achieve this by creating a helper json file with key-value pairs like:

`'river_name': \{`

    'close_beginning': 'new_highest_station_reg_number' OR None,
    'close_ending': 'new_lowest_station_reg_number' OR None

`\}`

### Rivers and completed rivers

Rivers and completed rivers are ordered lists of the station reg numbers. 

We group the stations by rivers and sort them in descending order by their heights above the Baltic Sea to get the rivers.

Next, we append each river by the connection helper json to get the completed rivers. We save the completed rivers in a json file.

### Building the Water Network Graph

The Water Network Graph is the union of the completed rivers (as a networkx graph obviously). We save this graph in a gpickle file after creating it.

### Building the Flood Wave Graph

#### Vertices

First, for ALL stations, we search for delta-peaks. Save them in json files. 

#### Edges

Now we need the completed rivers. We run through the set of all completed rivers and run the edge-finding algorithm on each of them. In the end, we take the union of the sets of edges to get the set of all edges. 

#### Put the pieces together

We create the Flood Wave Graph with the given vertices and edges using networkx. We save it in a gpickle file.

## Analysis

### Type 1

We can visualize the Flood Wave Graph along a given path in the Water Network Graph. This is nothing new. 

### Type 2 

We can extract and select flood waves (with or without equivalence classes, spatial and temporal filtering, etc). We are able to calculate slopes and velocities, it is possible to do all kinds of statistics on these. 

### Type 3

We are interested in flood waves that reached a specific station at a specific time. For this, we take the subgraph of the Water Network Graph span by those nodes from which there is a path to the desired station. Next, we select the subgraph of the Flood Wave Graph with the help of the previous nodes. This way, we now have a "small" flood wave graph with a sink. 

We want to create an interactive plot which works in the following way. First, we choose a date when a delta-peak occurred at the desired station(the sink). There might be multiple edges ending in this vertex, so now we have to choose the starting point of the edge (a date) at the station one step above the sink. If there are 0 or 1 options, then the algorithm automatically does its job. We do this until we have no more options left. 

# Implementation diagram

![water_network_thesis_3 drawio](https://github.com/user-attachments/assets/e7d8cebc-c07d-4dfd-8352-32baf324ac79)

Arrows on the diagram mean instantiation. Arrows coming from the WNG building were colored blue, and arrows coming from the FWG building were colored green. This is only for visual purposes, so their crossings are not misunderstood.

## Description of classes

### Data loading

The `DataLoader` downloads all necessary data from Google Drive. Then, `DataHandler` preprocesses all data if necessary and saves them into member variables. The member variables are

- `self.station_names`: dictionary, the keys are the reg numbers and the values are the station names
- `self.river_names`: list
- `self.time_series`: dictionary, the keys are the reg numbers and the values are the time series
- `self.null_points`: dictionary, the keys are the reg numbers and the values are the null points
- `self.coordinates`: {reg_number_1: {"latitude": latitude, "longitude": longitude, "height": height}, ...}
- `self.river_connections`: explained above, [here](https://github.com/Water-Data-driven-Research/generalized-flood-wave-graphs/wiki/Implementation#connection-between-the-rivers)

### Water Network Graph building

The `StationRiverCreator` class 
