# parameters

public List<Fruits> fruits - a list which contains the type Fruits

private int size- the number of the fruits

private game_service num - the game server we're working on


# Methods:

 FruitsAlgo(): default constructer

List<Fruits> FruitList(List<String> temp)- gathers the data for each of the fruits in the list from a json string

int getSizeFruits()- returns the number of the fruits in the server

FruitsAlgo(game_service numGame) - a builder which gathers the data from the game service and puts the in the parameters
