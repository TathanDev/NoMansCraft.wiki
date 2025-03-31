# Events 

Discover the NMC's events you can hook to add functionnality to your addon !

## Planets Events

class : `PlanetsCreationLifecycle`
package : `fr.tathan.nmc.common.events.custom`

### PRE_PLANET_LEVEL_CREATION

- `planet` : The planet registered.
- `holder` : The dimension type of the planet.
- `generator` : The noise generator of the level.
- `context` : The context of the packet.

### POST_BIOMES_SELECTION

- planet : The planet registered.
- biomes : The list of biomes of the planet.


## Systems Events

class : `SystemsCreationLifecycle`
package : `fr.tathan.nmc.common.events.custom`

### POST_SYSTEMS_CREATION

- container : The List of all the Systems and Planets.
- systems: The number of systems created.