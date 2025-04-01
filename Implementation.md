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

### Coordinates

We use Uniform National Projection (Egységes Országos Vetület (EOV) in Hungarian). The coordinate axes are oriented in a north-east (NE) direction, meaning the positive X-axis points north, and the positive Y-axis points east.

### Stations

First, we create the theoretical stations (a dictionary) from the meta data:

`{'station_reg_number_1': {`

    'river_name': river_name,
    'station_name': station_name,
    'EOVy': eovy,
    'EOVx': eovx,
    'null_point': null_point

`}, ...}`

### Connection between the rivers

We need a file (possibly a json) which lists the connections between the rivers in the following way. Given a river R, we might have to add one or two stations to it in order to get its completed version. We can achieve this by creating a helper json file with key-value pairs like:

`'river_name': {`

    'close_beginning': 'new_highest_station_reg_number' OR null,
    'close_ending': 'new_lowest_station_reg_number' OR null

`}`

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

![water_network_thesis drawio (10)](https://github.com/user-attachments/assets/7bdee787-614c-42a0-91aa-58597717811d)

Thick red arrow means inheritance.

## Description of classes

### Data loading

The `DataDownloader` downloads and all necessary data from Google Drive with its `download_data()` method.

Then, the `DataLoader` loads the downloaded data with its `load_data()` method.

Then, `DataHandler` preprocesses all data if necessary and saves them into the member variables of `DataInterface`. The member variables are

- `self.station_names`: dictionary, the keys are the reg numbers and the values are the station names
- `self.river_names`: list
- `self.time_series`: pandas DataFrame containing the time series
- `self.coordinates`: `{reg_number_1: {"EOVx": eovx, "EOVy": eovy, "null_point": null_point}, ...}`
- `self.river_connections`: explained above, [here](https://github.com/Water-Data-driven-Research/generalized-flood-wave-graphs/wiki/Implementation#connection-between-the-rivers)

`GeneratedDataLoader` loads and saves generated gpickle files such as rivers, completed rivers, the WNG or the FWG. 

### Water Network Graph building

#### `StationRiverCreator`

- `create_stations()` creates the theoretical stations:

`{'station_reg_number_1': {`

    'river_name': river_name,
    'station_name': station_name,
    'latitude': latitude,
    'longitude': longitude,
    'height': height_above_the_Baltic_Sea

`}, ...}`

- `create_rivers()` creates the rivers. The rivers are lists of reg numbers, and the ordering is from greatest to lowest height above the Baltic Sea. 

- `create_completed_rivers()` creates the completed rivers using the json file describing the connections between the rivers. The completed rivers (lists) will be saved into a json file like `{f"cl_{river_name_1}": completed_river_1_list, ...}`.

The results are saved into the member variables of `StationRiverDataInterface`.

#### `WaterNetworkGraphBuilder`

- `create_vertex_graph()`: creates and saves the graph containing the isolated nodes
- `create_river_paths()`: creates and saves the graphs containing the river paths
- `create_completed_river_paths()`: creates and saves the graphs containing the completed river paths
- `create_water_network_graph()`: creates and saves the WNG 

The results are saved in the generated folder and into the member variables of `WNGDataInterface`.

### Flood Wave Graph building

#### `FloodWaveGraphPreparer`

- `find_vertices()`: runs through all time series and finds delta-peaks

- `find_edges()`: runs through all completed rivers and finds edges connecting delta-peaks

Results are saved into the member variables of `FWGPreparerDataInterface`.

#### `FloodWaveGraphBuilder`

- `read_flood_wave_graph()`: optional

- `build_flood_wave_graph()`: puts the pieces together

- `save_flood_wave_graph()`: optional

Results are saved into the member variables of `FWGDataInterface`.

### Analysis

Each analysis block starts with a filtering of the FWG. `FWGSelectorBase` does spatial and temporal filtering on the Flood Wave Graph. The temporal filtering is straightforward (keeps nodes between two dates). For the spatial filtering, we create multiple child classes that first filter the WNG. After the filtering of the WNG, each class runs the base run function, which filters the FWG in the desired way.

- `WNGPathFWGSelector` looks for a path between two nodes in the WNG. If there are multiple paths between the nodes, we choose one with the help of the `through` variable, which is a list of additional nodes that specify which nodes we would like the path to go **through**. 
- `WNGSinkFWGSelector` looks for the maximal subgraph of the WNG with a given sink.

#### Type 1

`WNGPathFWGPositionCreator` creates the positions of nodes for plotting. The plotting happens in the test notebook. 

#### Type 2

`FloodWaveExtractor` searches for flood waves in the weakly connected components of the graph. `FloodWaveHandler` helps it find the possible starting and ending nodes of the flood waves. 

After this, `FloodWaveSelector` filters the flood waves. This filtering or selection depends on what we want to analyse. 

Finally, `FloodWaveAnalyser` uses its 

- `count_flood_waves()`, 
- `get_slopes()`, 
- `get_velocities()`

methods to analyse the flood waves. 

#### Type 3

`WNGSinkFWGPlotter` gets the subgraph of the WNG with given sink with method 

- `get_subgraph_with_sink()`. 

Then, 

- `preprocess_interactive_plot()` 

preprocesses data in order for us to be able to easily create an interactive plot in a notebook. 

## Actions

The following functionalities are tested. 

- for a pre-defined 15 elements long time series, the FWG building algorithm finds the right nodes and edges
- WNG and FWG path filtering is successful
- Flood wave extraction is successful
- Flood wave selection by impacted stations is successful
- Flood wave selection by duration is successful
- `FloodWaveAnalyser` returns the correct values 

## Modules

- _data_
  - meta_data.csv
  - time_series.csv
  - connectivity.json
- _src_
  - _data_handling_
    - dataloader.py
    - data_handler.py
    - generated_dataloader.py
  - _wng_building_
    - station_river_creator.py
    - water_network_graph_builder.py
  - _fwg_building_
    - flood_wave_graph_preparer.py
    - flood_wave_graph_builder.py
  - _analysis_
    - _dynamic_
      - fwg_selector_base.py
      - wng_path_fwg_selector.py
      - wng_sink_fwg_selector.py
    - _static_
      - flood_wave_analyser.py
      - flood_wave_extractor.py
      - flood_wave_extractor_interface.py
      - flood_wave_selector.py
      - position_creator.py
    - _utils_
      - wng_path_fwg_plot_preparer.py
      - wng_sink_fwg_plot_preparer.py

## Steps of implementation

### Step 0

- restructure all data in two files: one containing all water level time series and one containing all meta data
- upload the files to Google Drive

### PR 1

- create class skeletons
- implement data loading 

### PR 2 

- implement the creation of the following data structures:
  - stations
  - rivers
  - completed rivers
  - WNG

### PR 3

- implement the vertex and edge-finding functions for the FWG
- build the FWG

### PR 4

- implement analysis type 1

### PR 5 

- implement analysis type 2

### PR 6

- implement analysis type 3
