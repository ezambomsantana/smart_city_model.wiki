## InterSCSimulator Scenarios

To create a simulation scenario, it is necessary to create three mandatory input files:

* config.xml to define simulation parameters such as total time and path to input and output files.
* map.xml with the city road network graph, normally based on an OpenStreetMaps file.
* trips.xml containing all the trips that must be simulated.

also, it is possible to create other three optional files:

* metro.xml with the subway graph of the city.
* buses.xml containing the buses lines of the city.
* park.csv with park spots in the city graph.

There are some examples scenarios at:
https://github.com/ezambomsantana/interscsimulator_scenarios