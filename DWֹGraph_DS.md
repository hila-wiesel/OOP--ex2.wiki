
This class implement the interface of directed weighted graph.

## Feilds:
Each object that created in this class has private fields:
* nodes 
* edgesOut
* edgesIn
* numEdge
* numNode.
* ModeCount - keeps the number of changes that happened in the graph.

## Functions:
* #### getNode() - 
   returns the node_data by the node_id,
* #### getEdge() - 
   returns the data of the edge (src,dest), null if none.
* #### addNode() - 
   adds a new node to the graph with the given node_data.
* #### connect() -
    Connects an edge with weight w between node src to node dest.
* #### getV() -
   This method returns a pointer (shallow copy) for the collection representing all the nodes in the graph.
* #### getE() -
   This method returns a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).
* #### removeNode() -
   Deletes the node (with the given ID) from the graph and removes all edges which starts or ends at this node.
* #### removeEdge() -
   Deletes the edge from the graph
* #### nodeSize() -
   Returns the number of vertices (nodes) in the graph
* #### edgeSize() -
   Returns the number of edges (assume directional graph).
* #### getMC() -
   Returns the Mode Count - for testing changes in the graph.
 