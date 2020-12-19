This class represent a agent in a pokemon game, that is goal is to eat the pokemon that exist in the game.

## Fiels:
* id
* value - increasing when he eats pokemon, in accordance on the pokemon's value
* pos - location
* src_id - src of the edge that he stand on 
* dest_id -  dest of the edge that he stand on
* distance_fromSrc
* speed -  increasing when he eats pokemon, in accordance on the pokemon's value

## Functions:
* #### getId -  
   Ruturn the id of the agent
* #### getValue -  
   Ruturn the value of the agent
* #### setValue - 
   Allows changing the value of this agent- use by algorithms, in the accurate time (after eating pokemon).
* #### getPos - 
   Ruturn the locaion of the agent
* #### setPos - 
   Allows changing the location of this agent- use by algorithms, in the accurate time (after moving).
* #### getSrc_id - 
   Return src of the edge that he stand on.
* #### setSrc_id - 
   Allows changing the src_id of this agent- use by algorithms, in the accurate time (after moving to another edge).
* #### getNextNode - 
   Ruturn the dest of the agent.
* #### setNextNode - 
   Allows changing the dest of this agent- use by algorithms, in the accurate time (after choosing pokemon as a dest for this agent).
* #### getDistance_fromSrc - 
   Ruturn the distance of the agent from src node.
* #### setDistance_fromSrc - 
   Allows changing the Distance_fromSrc of this agent- use by algorithms, in the accurate time (after moving).
* #### getSpeed - 
   Ruturn the speed of the agent
* #### setSpeed - 
   Allows changing the Distance_fromSrc of this agent- use by algorithms, in the accurate time (after eating a pokemon).