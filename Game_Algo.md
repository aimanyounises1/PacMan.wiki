# parameters

DGraph GraphGame - this is the graph were working on
FruitsAlgo fruits- this contains all the fruits in the game server we're working on
game_service server - this is the game server
int numOfRobot- the number of robots in the server


# Methods

Game_Algo(game_service game)- constructer that gets the data of the game_service and places them in our graph, fruits_Alog, classes

edge_data getEdge(Fruits fruit)- returns the edge that the Fruits "fruit" in on

double distance(Point3D p1, Point3D p2)- calculates the distance between 2 points

List<edge_data> getListOfEdgeF()- returns the list of all the edges in the graph

void locationRobot()- places the robot on top of a node that is the nearest to a fruit on an edge with the minumum weight

void nextNode(Robots r, DGraph graphGame) - calculates where the next node the robot should go to




