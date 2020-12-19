This class represents a multi Agents Arena which move on a graph - grabs Pokemons and avoid the Zombies.

# Field:
### Each object has private feilds:
* _graph
* _agents
* _pokemons
* game
*  _info
### There is few static feilds:
* EPS1
* MIN
* MAX


# Fanctions:
* #### getGame -
    Return the game of this arena
* #### getPokemons
    Ruturn the pokemons collection.
* #### setPokemons -
    Allows changing the pokemons collection of this arena.
* #### getAgents -
    Ruturn the agents collection.
* #### setAgents -
    Allows changing the agents collection of this arena.
* #### getGraph
    Ruturn the graph.
* #### setGraph -
    Allows changing the graph of this arena.


###  Functions for reading json string and load objects:
* #### load_agents-
    loading data from the server about all the existed agents, and make collection from it.
* #### update_agents -
    loading data from the server about all the existed agents, and update the fields that was changed in each of the existing agents.
* #### load_pokemon -
    loading data that was given from the server, and makes pokemon objects from him.
* #### load_graph -
    loading data that was given from the server, and make new graph from it.
* #### read_gameDetails -
    reading the game details, like number of pokemons and agents in this level. 
    