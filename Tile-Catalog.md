This list is written in order of numerical ID, it is not complete, I hope to complete it soon! More tiles will be added as they come in through updates.

## (0) Cave Floor
![](https://i.imgur.com/tzyXG0y.png)

Simply a floor tile, no more, no less. It is black with an equally likely chance to have one of the four following light gray characters on it: single quote ('), period (.), double quote ("), or a comma (,). The player can place entities on it and walk through it.

## (1) Cave Wall
![](https://i.imgur.com/lqqMk7K.png)

Simply a barrier, no more, no less. It is light gray with no character. The player can't place entities on it or walk through it.

## (2) Spawn
![](https://i.imgur.com/gnY0XEa.png)

This is the tile that the player starts the level on. It is transparent. Players can place entities on it and walk through it. If there is more than one in the game, the game is likely to crash or otherwise act unpredictably.

## (3) Wooden Sign
![](https://i.imgur.com/qW8JTpT.png)

This is a sign that contains messages in its description for the player to read. Messages come from a hard coded list and are chosen through metadata. The sign is brown with a white ampersand (&) character. The player cannot place entities on it but can walk through it.

## (4) Locked Gate
![](https://i.imgur.com/XmvtFUX.png)

This is a barrier that, unless activated somehow, will block the player's progress. It is brown with a grey equals (=) character. While it is inactive, the player cannot place entities on it nor walk through it. Once it is activated, it becomes transparent and the player can place entities on it and walk through it.

## (5) Keyhole
![](https://i.imgur.com/Iuj45N0.png)

The partner of the locked gate. It is brown with a grey O character. It behaves exactly like the locked gate, except that items can be placed on it and, if a key of the same metadata value as the keyhole is placed on top of the keyhole, it will activate the keyhole and any other keyholes and locked gates of the same metadata value, causing them to disappear.

## (6) Pressure Pad
![](https://i.imgur.com/icjNEbd.png)

This is a tile that can be used to activate other tiles. It is dark grey with a grey plus (+) character. The player can place entities on it and walk through it. If the player stands on it or places an entity on it, any inactive objects of the same metadata value (such as gates and pistons) will become activated until the player steps away or picks up the entity.
