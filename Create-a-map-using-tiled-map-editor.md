# Intro
The designers created the map using [Tiled Map Editor](http://www.mapeditor.org/) v0.5.1. The output of this software is used in the [tools/maps section](https://github.com/browserquest/BrowserQuest/tree/master/tools/maps). The tmx file generated needs to be "all XML" to be handled by the export functions. Indeed tiled map editor can either generate (see software preferences):
* XML (big files, interpreted by the export script);
* XML w/ base64 blobs (not handled);
* XML w/ base64 gzipped blobs (not handled);
* XML w/ base64 zlib zipped blobs (not handled);
* csv files (not handled).
The gzipped versions can be 300 times smaller than their 100% XML counterpart, yet to this day the only format handled is the all XML. Make sure the "saving" settings are right in order to be able to export the maps.

# Layer types
In tiled map editor, there are mainly two types of object layers that can be superimposed: areas and tiles.
* ![Areas](http://img202.imageshack.us/img202/7351/areasg.png) ← Areas
* ![tiles](http://img716.imageshack.us/img716/6849/tilesd.png) ← Tiles
The meaning of each layer (and each object in each layer) is dictated by some info added in the file.
## Layer export
After JSON export, only the "ticked" layers -or at least only the ticked tiled layers TODO, verify) will be integrated in the exported map. Here is a list of layers and whether or not they were ticked in the map provided by the designers :
* 