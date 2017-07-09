# Item Networks

### Tubes
Tubes are your medium for the transportation of items, they follow some simple rules.
* Items in tubes will always go to the closest possible exit.
* After all possible exits have been exhausted by an item, it will start from square one and begin trying to find a new exit
* If there's nowhere for an item to go, it will return to it's entrypoint and cause a jam.
* If a tube is coloured, only items of that colour or no colour can enter it.

### Network Entry Points
An entry point of a network is any block that will insert items into a tube, the simplest example of this would be the transposer, entry points will attempt to insert items into a tube, if it fails to do so the item will be stored in an internal buffer. If the buffer has an item in it and it's unable to place it anywhere the entry point will become jammed, the best way to avoid this is by creating overflow chests to handle any excess itemstacks.

### Network End Points
Network end points are automatically determined by tubes, you don't need to mark your end points with any blocks, you could place a transposer if you wanted but it wouldn't provide any benefit.

### Inline Nodes
Any entry point node can be used inline, this allows you to create more advanced sorting systems than just the vanilla colours could provide. For example, you can place a filter halfway through a network with a piece of cobblestone inside it to filter out any excess cobblestone.