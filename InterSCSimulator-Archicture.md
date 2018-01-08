## InterSCSimulator Architecture

InterSCSimulator has four types of Erlang modules, the actors which are the simulation abstractions, the parsers which read the input files, the main module that creates the scenario, and other modules with utilities functions.

### Actors

All the actors in InterSCSimulator have the name class_*.erl the complete list of the actors are:

* Car: represents a car moving in the city. The idea of this actor is go though a path in the city graph from an origin to a destination.
* Person: represents a person moving in the city on foot, by bus, or by subway.
* Subway: contains the subway graph, when a person travel using the metro, sends a message to this actor, which calculates the time that the person will spend in the subway.
* Log: In the old versions were used to write the events in the output file, nowaday just create the file and insert it in the options ETS table (see in Links section).
* Street: create the ETS table with all the links of the city graph.

### Parsers

All the parsers in InterSCSimulator have the *_parser.erl.

### Main Module

### Utilities Functions



### Links

1. ETS Tables - http://erlang.org/doc/man/ets.html
2. Digraph - http://erlang.org/doc/man/digraph.html

