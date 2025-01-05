# Plant Care

## Gameplay Overview
- Plants have to be taken care of everyday by the player.
- Each plant has its own needs and requirements.
- They take time to grow and can be harvested multiple times until the player chooses to remove them or when the season changes.
- Player has to be careful not to over-water the plants and make sure to put them on the right spot for them to have enough sun light.
- If plants are overwatered or suffer from a lack of water they might start to deteriorate!

***

## Technical Implementation 
- Plants are instantiated as Prefabs in the NodeTree when a Player plants a seed on a SoilTile. 
- Only one Plant can exist on one SoilTile.
- Soil and Plants are rendered via a TileMapLayer
  - Each Plant has their own tileset with set id
  - The tileset is iterated through whenever the plant's stage changes, so the apprearance changes
- All Plants have a set of Growth stages that they cycle through, each of these stages have information and requirements:
  * DaysToGrow
  * Minimum & Maximum Waterlevels for growth
  * Minimum & Maximum Sunlevels for growth
  * Absorption & consumption rates of water/sun
  * isHarbestable
- Plantcontroller is responsible for updating all the plants for updating the plants on day change and midday

***
 
### How to make new Plants?
- Create a PlantData Resource with requirements for 7 Stages (Seed, Sprouting, Vegetating, Budding, Flowering, Ripening)
- Add a TileSet for the Plant and note the id of the tileset you added down in PlantMap.cs `GetTileSetId`
- Add the item (seed), that is used to plant the plant, add a SeedComponent to the item that refers the PlantName