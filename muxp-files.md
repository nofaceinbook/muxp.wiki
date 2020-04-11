Muxp files are text files defining the mesh changes for a dsf file containing the mesh for a one by one degree tile.
The definitions are organized as yaml configurations.

### At minimum the following keys are required:
* **muxp_version:** This float type is identifying the version of muxp used for this muxp files. This will allow future versions of muxp to handle older definitions. Current version is 0.1.
* **id:** A string with unique id of the muxp file. This id is also stored in the updated dsf files and thus allows to see what changes have been performed for that updated mesh.
* **tile:** This is the one by one grid tile definition with latitude and longitude as it is used for the dsf files e.g. +50-001 
* **area:** This specifies the corner coordinates of the area that will be adapted as 4 float values (lower latitude, higher latitude, lower longitude, higher longitude). This area is extraced, adpated by muxp and inserted again in the dsf file. So make sure that alle your changes are within this area.

### Optional keys:
* **description:** This string allows you to give some more details an the changes.
* **author:** Allows you to add you as an author for that fiel (type string).

Everything after '#' is interpreted as a comment.

### Then following commands are supported:
To be done
    
