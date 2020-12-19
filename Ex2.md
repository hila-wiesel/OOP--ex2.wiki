This class exists for running the game of Ex2.
## Fiels:
* _win - frame
* _ar - arena
* gameDetails
* numOf_agents
* numOf_pokemons

## Function:

* #### main function:
    Create a new Thread- of Ex2, and start him. For the ability to make "sleep" for this thread at the game.

* #### run function:
    This is the "main" for the new client thread.
    * Preparation for the game: set all the agents- each agent on different pokemon's src node, and the rest randomly.
    * Start the game
    * Play the game by "moveAgants" function - the chosen strategy.

* #### init -
    **1.** Load from the server all the details game-
    * the graph that this level runs on.
    * num Of pokemons and their locations
    * num Of agents.

    **2.** Setting frame details for Visualization of the game.


* #### Strategy functions:
  * #### moveAgants - 
    The chosen strategy functions for choosing the next node for each of the agents on a node (not on the middle of the edge):
    Go over the agents - for each agent find the closest "profitable" pokemon, the cheapest one- that (time to reach him) / (his value) is the lowes.
    But - if the agent is already on a pokemon dest node - he will set to eat him first. 
    Otherwise, if the agent is already on a pokemon src node - he will set to eat him.

  * #### profitable_pokemon - 
    helper function - find the most profitable pokemon for the given agent, by check each of the pokemons.


 ## Sleep in the game:

In order to save computer operations during the game, we will perform a sleep for the client thread.
If we will not do this, the computer performs the strategic functions at about 10000 per second.

To determine the optimal sleeping time - I calculated the arrival time of each agent to the Pokemon he wants to eat,
using the "shortestPathDist" function for getting the distance, and divide it by the agent's speed.

In order not to hurt the visualization of the game, and avoid freeze screen in it, I made a conversion of the optimal sleep time, by ranges, to more balanced sleep time.