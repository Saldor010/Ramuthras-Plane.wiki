So, the mapmaker will be updated eventually to be incredibly user friendly and astoundingly simple to use, but until that point, all you have is this wiki page to comfort you as you step into..

# Mapping in Ramuthra's Plane

To get started, you'll first want to come up with a name for your map/level (we'll be using the terms interchangeably, but a map and a level are the same thing). Once you've done that, open up your console and type in the following command:

`path/to/rmplane.lua mapnamehere` 

Once you've done that, you'll be greeted with an empty map to play around with. You can use the arrow keys or WASD to move your camera. At the bottom of your screen, you will see Camera X and Camera Y, which represent the coordinates of the top left pixel of your screen, with respect to your map. Move to a roughly central location on the map (such as 100,100) and we'll start our level there.

There are two types of objects in Ramuthra's Plane: tiles and entities. Tiles are static, as in they don't move, and are generally meant to lay out the structure of the map. Entities are anything that can be picked up, such as rocks and keys.

To start off our level, we'll place a spawn tile for our player to begin the level on. To do this, click the "Tile ID" textbox, enter the ID for the tile we want to add (in this case, it will be 2), click the "Tile" button directly below the textbox, then click somewhere on the map. You should see a white X on a red background in the middle of the map. If you right click on the tile, the info panel on the right hand side of the screen will tell you what kind of tile it is (it should say "Spawn") and what metadata value it has (0).

We can continue developing our level by creating a room to start our player in. We can do this by placing some cave walls (tile ID 1) and some cave floors (tile ID 2). If at any point we want to get rid of a tile/entity, we can click the "DELETE" button and then click on the offending object to remove it.

Once we're content with the structure of our level, we can start adding some gameplay. To start off simple, let's make a key and gate puzzle. To do this, we're going to create a key entity. Adding entities is just as easy as adding tiles, just type in the entity ID into the "Tile ID" text box and click the "Entity" button, then click anywhere on the map. To add a key entity, we're going to use entity ID 1 and we're going to add a metadata value by typing in a random number into the "Metadata" text box before we click on the map to add our key.

Now that we have our key on the map, we'll add our gate. To add a gate to our map, we should first add a keyhole tile for our key to fit in (tile ID 5), but we need to make sure the metadata value for our gate is the same as our key. If we want to make our gate larger than one tile, we can add some locked gate tiles (tile ID 4), again, keeping in mind that the metadata should be consistent with our key and keyhole.

Now that we've gotten to this point, your level should look something like this:
![](https://i.imgur.com/kVoASMt.png)

Let's go ahead and test our level to make sure everything is working okay. To test your level, press the "Test Level" button. Walk around, get a feel for your level, and be sure to test that your key actually opens the gate, if it doesn't, it probably has a different metadata value. When you're done, press CTRL to return to editing. If you accidentally pressed CTRL twice, then you may be freaking out because you just exited the mapmaker and lost your level. Don't worry, any time you test your level, it is saved under "autosave.rpmap" in your maps directory, so nothing is lost. To save your level properly, click the save button in the lower left hand corner of the screen.

Congratulations, you know the basics of mapping in Ramuthra's Plane! Everything from this point onward is just figuring out how different tiles/entities interact with each other and making sure that you calculated metadata values correctly. **If you want to experiment with other tiles and entities, you can check out the** [tile](https://github.com/Saldor010/Ramuthras-Plane/wiki/Tile-Catalog) **and entity catalogs to look up their IDs and learn a bit more about how they work.** If you need any help, don't hesitate to DM me (Saldor010#1406 on discord). Good luck on your mapping adventures!