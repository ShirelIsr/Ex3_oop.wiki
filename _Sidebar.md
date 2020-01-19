A class that represents a robot-type object, representing the player in the game.

***
**parameters:**
* int src - the vertex on which the robot is in the graph.
*  int dest - the vertex that the robot needs to reach.
* int id - The serial number and ID of the robot.
* int speed-robot's speed.
* double value - The amount of points the robot has accumulated.
* List <node_data> Path = new ArrayList <node_data> () - List of vertices representing the shortest path the robot mount needs to go to "gain" fruit.

***
**Methods:**
* initBot (String json) - Initializes and realizes a robot from a json file.
* setLocation (Point3D l) - Receives the location of the robot.
* getLocation () - Returns the location of the robot.
* setSrc (int src) - Gets the robot vertex vertically on the graph.
* getSrc () - Returns the current vertex of the robot on the graph.
* setDest (int dest) - Gets the target vertex of the robot.
* getDest () - Returns the target vertex of the robot.
* addV (double value) - Updates the amount of points earned by the robot.
* getV () - Returns the amount of points the robot has accumulated.
* getId () - Returns the robot ID.
* setPath (List <node_data> Path) - Updates the list of vertices to the robot's path.
* List <node_data> getPath () - Returns the list of vertices to the shortest path of a robot.