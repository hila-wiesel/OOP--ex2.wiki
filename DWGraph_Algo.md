This class implement the interface of graph algorithms.

## Feilds:
Each object that created in this class has private field:
* graph - that the object can do changes on it.

## Fanctions:

### Main fanctions:

* #### init() -  
   initialize the graph_algorithms object a specific graph to work on

* #### getGraph() -  
   Return the underlying graph of which this class works.

* #### copy() -  
   Making a deep copying for the graph, by copy constructor that coping all the nodes first, and than creating the fitting edges, and fitting goe_location objects. 



* #### isConnected() -  
   This function return whether the graph is connect or not.
   using the helper function- Dijkstra to get the distance from each node to all of the rest, and checking if there in a node that the distance between them is infinite (no way between them).
 
* #### shortestPathDist() -  
   This function return the length of the shortest path from src node to dest node, using the helper function- Dijkstra to get the distance from src to dest.
    return -1 if there is no path between the two.

* #### shortestPath() -  
   This function return the shortest path from src node to dest node, using the helper function- Dijkstra to get the the previously node from each node that in the shortest path back from dest to src.

* #### save() -  
   This function save the graph  in JSON format to a new file in the given string name file.

* #### load() -  
   This function load the details from the given file and create a new graph in accordance to it, and init the graph to the WGraph_Algo.


### Helper fanctions:

* #### Dijkstra -   
   This private function use in this class for help an other algorithms get the shortest path between two nodes, the shortest path length and decide whether the graph is connect or not by moving from the src node to its neighbors and set their tag (that save distance from src) in accordance to the weight between them, and then moving to each of their neighbors and set their tag accordance to the weight between them plus their "parents" tag cetera. at the same time Dijkstra saves the parent (previously node) for each node, for using in in other function.

* #### restartDis -   
   restart the info - necessary before using the Dijkstra algorithm (that change info) 

