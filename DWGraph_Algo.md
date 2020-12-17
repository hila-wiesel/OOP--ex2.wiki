This class implement the interface of graph algorithms.

## Feilds:
Each object that created in this class has private field:
* graph - that the object can do changes on it.

## Fanctions:

/** initialize the graph_algorithms object a specific graph to work on */
* init()

/** Return the underlying graph of which this class works. */
getGraph()

/** Making a deep copying for the graph, by copy constructor that coping all the nodes first, and than creating the fitting edges, and fitting goe_location objects. */

/** Making a deep copying for the graph, by copy constructor that coping all the nodes first, and than creating the fitting edges, and fitting goe_location objects. */
* copy()

/**  This function return whether the graph is connect or not.
 * using the helper function- Dijkstra to get the distance from each node to all of the rest,
 * and checking if there in a node that the distance between them is infinite (no way between them).
  */
* isConnected()

    /** This function return the length of the shortest path from src node to dest node
     * using the helper function- Dijkstra to get the distance from src to dest
     * return -1 if there is no path between the two.
     */
* shortestPathDist()

    /** This function return the shortest path from src node to dest node
     * using the helper function- Dijkstra to get the the previously node from each node that in the shortest path back from dest to src
     */
* shortestPath()

    /** This function save the graph  in JSON format to a new file in the given string name file. */
* save()

    /** This function load the details from the given file and create a new graph in accordance to it,
     * and init the graph to the WGraph_Algo. */
* load()
