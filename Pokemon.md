This class represent a pokemon in a pokemon game.

## Feils:
* _edge
* _type
* _pos
* dest_id
* src_id
* distance_fromSrc
* agentOnTheWay

## Functions:
* #### getAgentOnTheWay - 
    Return true if anf only if there is an agent on the way to eat this pokemon.
* #### setAgentOnTheWay - 
    Allow to change the boolean value in "AgentOnTheWay", use by algorithms, in the accurate time ( after agent set to go toward this pokemon).
* #### getValue - 
    Return the value of this pokemon
* #### getType - 
    Return the type of this pokemon- for knowing which side on the edge the pokemon stand (directed graph) : 1 if he is on the edge fron the lower id (node) to the higher id (node).  -1 for the reversed edge.
* #### getPos - 
    Return the location of this pokemon
* #### getEdge - 
    Return the edge of this pokemon
* #### setEdge -
    Allow to change the edge for this pokemon, use by algorithms, in the accurate time (after reading from the server this detail).
* #### getDest_id - 
    Return the id of dest node of this pokemon.
* #### setDest_id - 
    Allow to change the dest id for the pokemon, use by algorithms, in the accurate time (after reading from the server this detail).
* #### getSrc_id -
    Return the id of src node of this pokemon.
* #### setSrc_id -
    Allow to change the src id for the pokemon, use by algorithms, in the accurate time (after reading from the server this detail).
* #### getDistance_fromSrc -
    Return the distance of the pokemon from src node.
* #### setDistance_fromSrc -
    Allow to change this distance, use by algorithms, in the accurate time (after reading from the server this detail).
* #### findEdge -
     Find which edge this pokemon stand on. by using function "isOnEdge" for all the edges of this graph.
* #### isOnEdge -
    Return true or false whether this pokemon stand in this edge.
    
