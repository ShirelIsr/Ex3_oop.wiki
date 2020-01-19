A package that contains the algorithms used by us in realizing the automatic game.

graph algorithms- The class holds a single graph and you can perform algorithms on those graphs.

***

parameters:
graph - holds the graph.

***

Constructors:
Graph_Algo () - inits an empty graph.

***

**Methods:**

* init (graph g) - Init this set of algorithms on the parameter - graph.
* init (String file_name) - Init a graph from file.
* save (String file_name) - Saves the graph to a file.
* isConnected () - Returns true if and only if (iff) there is a valid path from EVREY node to each other node. NOTE: assume directional graph - a valid path (a -> b) does NOT imply a valid path (b -> a).
* shortestPathDist (int src, int dest) - Returns the length of the shortest path between src and dest
* shortestPath (int src, int dest) - returns the shortest path between src to dest - as an ordered List of nodes: src -> n1 -> n2 -> ... dest (dijkstra).
* TSP (List targets) - computes a relatively short path that visits each node in the targets List. Note: this is NOT the classic traveling salesman problem, if you can visit a node more than once, and there is no need to return to source node - just a simple path going over all nodes in the list.
* copy () - Compute a deep copy of this graph.