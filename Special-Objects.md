Almost everything inside the game is created inside the level editor rather than an asset bundled with the game. The exception are a these special objects.

### Item Button
Items change how the player move in the game. If the pickup distance is set to zero players can choose to pick up the item by standing on the item Button and using the interact key. If the pickup distance is non-zero players will automatically pick up the item at the defined radius. It is recommended the item pickup ranges do no overlap, however if the player is in the range of multiple auto-pickup item buttons they will get the closer item. A visual display is created to show the player the radius on the X/Z axis, however the radius does extend above and below to the Y axis as well. Items can be locked by stars and/or the treasure completion in the level.

### Checkpoint 
When the player is reset, they will return to the last activated checkpoint with the item they had equipped when activating the checkpoint. If the player returns to an already active checkpoint with a new item the new item will be saved when the player is reset.

### Two-way teleporter
Two way teleporters are placed in pairs and transport the player to the other teleporter. Either teleporter may be locked by stars and/or the treasure completion in the level.

### One-Way teleporter
One-way teleporters are created placing a teleport-receiver and then creating any number of one-way teleporters. Players are able to travel from any of the one-way teleporters to the receiver, but never back through the receiver to any of the one-way teleporters. The one-way teleporters can each be independently locked by stars and/or the treasure completion in the level.

### Challenge Button
Challenge buttons are used to let the player collect stars inside the zone. Challenges have a variety of options:
* **Type**
     * **Stars** - Star challenges create a star to inside the level. If the challenge does not start activated, an arrow will show the direction of the star when activating the challenge. The challenge is completed when the star is collected.

     * **Coins** - Coin challenges create any number of coins in the zone. The challenge is completed when all coins are collected.

     * **Rings** - Ring challenges create a series of ordered rings in the zone. The challenge is completed when all rings are collected in the order they are created.
* **Index** - The number between [1-7] used to reference the challenge by lockable objects (items, other challenges, etc). Is unique for each challenge button inside the level. Any challenge button created after 7 are placed in the level will be inactive.
* **Color** - The color of the challenge button, collectibles, and particle effects.
* **Start Activated** - Whether or not the collectibles are visible in the level when the level starts. If they start out as activated the challenge button won't be visible to players.
* **Time** - The total amount of time available for the player to complete the challenge after starting. Not available if the challenge starts activated.
* **Visible Count** - The total number of rings that are visible in a ring challenge at once. Not available for coin/star types.
* **Reset** - Whether or not the any previously collected collectibles are respawned when the player is reset. Has no effect for star types.
* **Deactivate** - Whether or not the challenge is deactivated when the player is reset. Only available when 'Reset' is checked and the challenge does not start activated.
* **Requirements** - Whether or not another challenge must be completed to start this challenge. If 'Start Activated' is checked the collectibles will only spawn after all requirements are met.



### Zone Button
Zone buttons are placed in the park entrance and bring players to other zones in the park. Zone buttons placed within other zones are disabled. Zone buttons can be locked by a total treasure/star count in the park that must be collected by players before entering the zone.

**Zone Name** - Zone names are created from a zone button and will automatically be updated with the current name of the zone. Zone names are centered and fill the bounds defined by its scale without distorting the 3D font.

**Zone Screen** - Zone screens are created from a zone button and display the thumbnail of the level inside the park. Aspect ratios include 1:1, 4:3, and 16:9.

### Treasure Table
Treasure Tables display the total number of stars/treasures in a park along with how many a player has collected. Players can also enter the treasure room which is automatically generated for each park.

### Park Billboards
Billboards are used to travel to other parks from the game overworld and are currently unplaceable inside parks.
