# Loaders

Some fast and simple functions for you to place external configuration files on your game. This could also be used by modders.

### json_loader( path, globalVarString )
* path: will load all Jsons on this path (non-recursive)
* globalVarString: the global variable to store the map cointaining all the Jsons

Description: use this to (re)load all Jsons from a directory. This function will place all json files into a global map that could be called by map[? "FILENAME"] afterwards (all uppercase). If you call it again it will safely clear all jsons, recreate the main map(avoinding memory leaks) and load all jsons again. But I advise you to load this only when needed, at game start or when at a particular screen that reloads it. This function uses [json_decode()](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FEncoding_And_Hashing%2Fjson_decode.htm&amp;rhsearch=variable_instance_get_names&amp;rhhlterm=variable_instance_get_names) from native GML for the convertion. Refer to it to see the exact conversion details.


Pair this up with [map_get_default()](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#map_get_default-map-key-mydefault-) function on this Framework to retrieve default values when you don't have them on the Json.

