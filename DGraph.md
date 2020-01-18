# Patamerters

**HashMap<Integer, HashMap<Integer, EdgeData>> edges:** a hashmap that contains a hashmap that contains edges to access the edge that for example connects between node 1 and 2 in o(1) complexity we save the edge in a hashmap to accsses this hashmap from the outer hashmap we use the key of the source id which is 1 and to accsses this edge from the inner hashmap we use the the dest id as the key which is 2 in this example.
 
**HashMap<Integer, NodeData> verticals** :a hashmap that contains our nodes the key to access each node is by its id.

**HashMap<Integer, EdgeData> inner:** this hashmap is just to help us write the methods and has no use for the users

**int changes:** this acts as the version of the DGraph each change we do in the graph cases this paramter to increase by 1

**int edgecount:** the number of the edges in the graph