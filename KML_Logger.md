# Parameters

List<Robots> ro

List<Fruits> f

ArrayList<Point3D> points

DGraph graph

game_service game

FruitsAlgo fruits


# Methods

void init (game_service game,String s)- constructer that gathers the data from the game server and puts in our prarameters, starts the game and starts writing the kml file

String PlaceTheGraph()- this methods places the graph in the kml file

String PlaceMarkFruit()- this methods places the fruits in the kml file

String PLaceMarkRobots()- this methods places the robotsin the kml file

void run()- this methods writes the coerdinants of the roborts and fruits each half a seconds according to their locations as the game is runining



