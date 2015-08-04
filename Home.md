### Usage:
This tool edits the [Map Select menu](https://tcrf.net/The_Legend_of_Zelda:_The_Wind_Waker/Map_Select) left in The Legend of Zelda: The Wind Waker for debugging purposes. It is an essential tool for testing custom maps due to the lowered iteration time for getting to each map to test it.

1. Enable the Map Select menu via the instructions [found on this page](https://tcrf.net/The_Legend_of_Zelda:_The_Wind_Waker/Map_Select)
1. Extract root/res/Menu/Menu1.dat from a TWW GameCube image. You can either use Dolphin's Filesystem tab (Right Click->Properties->Filesystem) or a tool like GCRebuilder.
1. Open the extracted Menu1.dat with this tool.
1. Add, Remove or Edit categories as desired.
1. Add, Remove or Edit entries for each category as desired.
1. Save the newly modified file out to a location such as your desktop.
1. Re-insert the modified file into the ISO (overwriting the existing Menu1.dat on disk) using a tool like GCRebuilder. Dolphin does not support re-inserting files via the Filesystem tab.
1. Use the instructions listed in step 1 to load your newly modified menu.



### File Format Specification:

The file format is a simple header (with no MAGIC identifier), a list of categories, and then a list of entries. This format carries no MAGIC identifier and must instead rely on the extension (".dat") and the location on disk (root/res/Menu/Menu1.dat). Special care must be taken when specifying a Map name, Room index, Spawn index, and Layer Id as choosing an out-of-range variant of these will simply cause the system/emulator to soft lock when loading the map.

The file format for them are as follows:

	/* HEADER (0x08/8 bytes long) */
	0x00 - 0x01 CategoryCount; 			// Category Count
	0x01 - 0x03 Padding; 				// Padding (Always 0x000000)
	0x04 - 0x04 OffsetToCategoryList; 	// Offset to the first category, from the start of the file. Always 0x08.


Immediately following the header is a list of categories. Each category contains a name, and the number of entries it contains. It specifies the offset (from start of file) to its first entry, of which there are then n consecutive entries.

	/* CATEGORY (0x28/40 bytes long) */
	0x00 - 0x20 DisplayName; 			// Name used to display in the menu. 0x20 long - shift-jis encoded bytes, so up to 0x20 low-range ASCII or a mix of ASCII/2-byte encoded shift-jis ones.
	0x20 - 0x2 EntryCount; 				// The number of entries in this category.
	0x22 - 0x2 Padding; 				// Always 0x0000
	0x24 - 0x4 OffsetToEntryList; 		// Offset to the first entry, from start of file. Following that are EntryCount number of entries related to this file.

Finally, the tail end of the file is composed of a series of entries. These entries a display name (to describe the entry), a map name (to specify which map to load), a room number (which specifies which room within the map to load), a spawn index (which spawn point inside of the room to spawn at), and finally a layer id, of which layer of the map to load.

	/* ENTRY (0x2C/44 bytes long) */
	0x00 - 0x21 DisplayName; 			// Name used to display in the menu. 0x21 long - shift-jis encoded bytes.
	0x21 - 0x08 MapName; 				// Name of the map (as specified by its folder name in the root/res/Stage folder) to load.
	0x29 - 0x01 RoomNumber;				// 0 indexed, which room to load
	0x2A - 0x01 SpawnPointId; 			// 0 indexed, which spawn within the room to load. Unsure how spawn points in actual stages are handled, maybe a RoomNumber of 0xFF?
	0x2B - 0x01 LayerId; 				// Which layer to load. 0xFF is "Default", or no special layer, while 0-B are Layer's 0-B.

This completes the Debug Map Menu (Menu1.dat) format. There are no unknown values. Documentation by Sage of Mirrors, tool by Lord Ned.