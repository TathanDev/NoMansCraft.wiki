# No Man's Craft Config

You can directly configure in a GUI directly in-game via ModMenu. But others entries can only be accessed in the file located here : `YourInstance/config/nmc.json5`


## Systems Config

**minSystems** : The minimum number of systems that will be generated . Default : 5


**maxSystems** : The maximum number of systems that will be generated . Default : 10


**minPlanets** : The minimum planets a system can have. Default : 2


**maxPlanets** : The maximum planets a system can have. Default : 8


**planetDistanceFromEarth** : The distance of the planet from Earth. Used for the Stellaris' Rocket. Default : 900000



## Planet Config

**largeWorldChance** : The chance for a world to be a large biome. A random number between 0 and 100 will be generated. If it's higher than this value, the planet will have large biomes. Default : 80


**amplifiedWorldChance** : The chance for a world to be amplified. A random number between 0 and 100 will be generated. If it's higher than this value, the planet will be amplified. Default : 85


**oxygenChance** : The chance for a world to have oxygen. A random number between 0 and 100 will be generated. If it's higher than this value, the planet will have oxygen. Default : 20


**stormyPlanetChance** : The chance for a world to be stormy. A random number between 0 and 100 will be generated. If it's higher than this value, the planet will be stormy. Default : 20


**minLightningFrequency** : Minimum Lightning Frequency. This value is only used if the planet is stormy.


**minBiomes** : The minium biomes a planet can have.


**maxBiomes** : The maximum biomes a planet can have.


**veryColdBiomes** : A list of the biomes that can be generated in a very cold planet.


**coldBiomes** : A list of the biomes that can be generated in a cold planet.


**temperateBiomes** : A list of the biomes that can be generated in a temperate planet.


**hotBiomes** : A list of the biomes that can be generated in a hot planet.


**veryHotBiomes** : A list of the biomes that can be generated in a very hot planet.


**possibleBiomesColors** : This is a list of colors that are possible for the planet. 0 is the default color. This list is weighted. The higher the weight, the more likely the color will be chosen.


**possibleDefaultPlanetBlock** : This is a list of default blocks that are possible for the planet. This list is weighted. The higher the weight, the more likely the block will be chosen. Order : Temperate, Cold, Very Cold, Hot, Very Hot.