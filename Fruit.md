A class that represents a fruit type object, which allows the collection of points in the game.

***

**parameters:**
* int type-represents the type of fruit.
* double value - represents the level of fruit score.
* Point3D location - Saves the fruit location on the graph.
* edge_data edge - Saves the rib on which the fruit is found.
* graph g-saves the relevant graph within it.

***

**Constuctors:**

* public Fruit ( int type,Point3D locaiton, double value,graph g)-
* public Fruit(graph gui_Graph) -Creates empty fruit and initializes only the graph.

***

**Methods:**

* init Fruit (String json) - Initializes the fruit from the resulting json file data.
* setType (int type) - Updates the fruit type.
* getType () - Returns the type of fruit.
* setLocaiton (Point3D l) - Updates the fruit location.
* getLocation () - Returns the location of the fruit.
* setvalue (double value) - Updates the fruit score value.
* getValue () - Returns the fruit score value.
* setEdge () - Mounts the edge on which the fruit is located.
* getEdge () - Returns the edge on which the fruit is located.
* pointOn (Point3D a, Point3D b, Point3D c) - Auxiliary function for the fruit position on a edge, the function calculates whether a point is on a straight line and returns true and false respectively.



