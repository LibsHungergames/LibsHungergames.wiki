Map Configuration
=================
The map configuration file can be found in `maps.yml` in the plugins folder. 

##Config Options
- DeleteMap - To delete the LibsHungergames world on startup and regenerate it
  - Doesn't delete any maps, just wipes it and regenerates it
- GenerateChunks - If chunks should be pregenerated
  - If 'GenerateChunksBackground' is true, the pregeneration is run while players are online
- GenerateChunksBackground - If chunk generation should be run 'as needed' while players are online
- GenerateSpawnPlatform - If a spawn platform should be generated
- MapPath - The path to find the preset map files
  - Defaults to 'Maps' in the server's root directory (same directory as server jar)
- UseMaps - If the plugin should use the maps set in the maps directory instead of normal generation
  - Allows you to set custom maps for the games
  - Automatically deletes existing maps (IE: implies DeleteMap)
- SpawnPlatformBlock - The block to use for the spawn platform
  - Defaults to grass
- SpawnPlatformSize - The size of the spawn platform
- Border - worldborder configuration
  - Particles - If the border shold have particles
  - Blocks - If the border should have blocks
  - Block - The block to use for the border
    - Defaults to plain glass
  - **TODO**