The class creates a game and, with the help of algorithms, allows a manual play option (by the user).

***

**parameters:**
* game_service game - Stores the game data from within the server.
* ArrayList <Fruit> _fruit - A list that stores the given "fruits".
* List <edge_data> targets - A list that stores the ribs with fruit.
* HashMap <Integer, Bots> Robots -HashMap which contains the robots and saves them by the ID of each.
* graph _graph- contains the graph on which the game is held.
* private int botToMove- Saves the robot you want to move.
* private double x,y- Stores the points that are clicked in a user interface.

***

**Methods:**

* initGame (int scenario_num) - Gets the game number and creates the game based on server data, everything is called from the json file.
* setBots () - Returns a list of the fruit locations, allowing the bots to be strategically placed.
* moveRobot () - Allows the robots to move by the desired algorithm.
* setPath () - Updates the location of user-clicked points, when a robot is clicked Updates the robottomove field and if a relevant vertex is moved it returns the code number.
* getGraph () - Returns the graph on which the game is held.
* getFruits () - Returns the list of "fruits".
* getRobotes () - Returns a collection of bots that play the game.
* getGame () - Returns the game