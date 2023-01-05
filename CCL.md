# CCL Basics
CCL is simple. Really, it is very low level. There are many simple functions you can use to create your own world!

## Important Things to Know
First, you must understand a few things about the language. Some functions use the x-y coordinate system, measured in pixels to determine where to position things and how to size things. **[0, 0]** is located at the very bottom left of the screen, and increasing x moves right, and increase y moves up. Since the x moves from the left, if you ever need to place something from the right margin instead of the left, type **"window.innerWidth - "** in front of your value to place from the right. You can also do the same with y, and using **"window.innerHeight - "** instead, but it is futile, as the screen scrolls up when the player reaches a certain height.

That is the primary thing you need to know when you start programming in CCL.

## CCL Functions

### Create and Modify Terrain

Modifying and creating terrain in CCL is easy, there are only two functions, and one of them is only used for a special purpose.

The **createBlock()** function makes an interactable rectangle that acts as a platform or wall. These blocks are the primary building metric for your world. 

The **createBlock()** function has four parameters:
Width: how wide the block is (measured in pixels)
Height: how tall the block is (also measured in pixels)
X Position: how far left and right the block is placed on screen (this is measured in pixels as well)
Y Position: how far up and down the block is placed on screen (you get the idea)

When writing it out in CCL, it looks like this:

	createBlock(width, height, x, y);

For example, if I wanted to place a block that was 300px wide, 200px tall, 1000px from the left and 500px from the bottom, the code would look like this:

	createBlock(300, 200, 1000, 500);

It should be worth noting that if you wanted to place a block from the right of the screen instead of the left, you add **"window.innerWidth - "** in front of the pixel value. Using the last example, if I instead wanted to place the block 1000px from the right, it would look like this:

	createBlock(300, 200, window.innerWidth - 1000, 500);

Likewise, you can do the same thing with the Y position as well, using **"window.innerHeight - "** instead, but this is not recommended since the screen scrolls upwards when the main player climbs high enough from the floor.

Speaking of the floor, if the floor is causing you problems when you are building to your heart’s desire, you can remove it by using the **removeFloor()** function. Do note that if you do not have a platform under the player’s feet, you will fall offscreen with no way up except to rerun your code.

### Summon Dummy Creepers

You can summon dummy creepers into your world using **summonCreepers()**. They aren't very smart, and will probably get themselves into trouble. From experience, they can potentially break the physics engine, but it is rare. You can do whatever you want with them, get them stuck on ladders, blast them in another direction, have them trade for bombs, trap them in a hole, the choice is yours!

To summon the creepers, the code looks like this:

	summonCreepers(howMany, x, y, standManning);

For example, if I wanted to summon 6 creepers at **[1000, 500]** with normal AI, the code looks like this:

	summonCreepers(6, 1000, 500, false);

For 99.99% of any creeper control, you want to have the last parameter, **standManning**, to be false at all costs. This value is controlled by the game's code, and tells the game if a creeper is in charge of an active stand (see the "Create Stands" section). If a creeper should be just a normal creeper, this value is false, but if it is manning a stand, then the stand's ID number is used. If you put an ID of a stand that doesn't exist, the game will likely crash, but if the stand exists, then the creeper will act as if he is the owner of the stand, regardless of where you put him in the world space. He will also never move, jump, look around, or trade with other stands. All in all, if you want to simply summon some dummies for your own delight, then **keep the last parameter at false at all times**.

### Adding Aesthetics (Visual Elements)

There are a few things you can do to add some visual appeal to your world. They are pretty comical, but isn't that the whole point?

You can add signs by using **createSign()**. The code looks like this:

	createSign(width, height, x, y, text);

So, if I wanted to place a sign that said "I met The Rock in the backrooms", at **[600, 200]**, it might look like this:

	createSign(250, 85, 600, 200, "I met The Rock in the backrooms");

Make sure to surround the text with quotes.

You may need to experiment with the width and height a little, or the sign will look comically too wide, or the text will clip off the sign itself. I find that for text that only needs a single line, a height of 45 pixels works best, and for two lines, 85 is good. My assumption is that for every line the text needs, you add 40 pixels to the height of the sign itself.

You can add arrows by using **createArrow()**. The code looks like this:

	createArrow(x, y, direction);

So if I wanted to place an arrow at **[400, 300]** pointing up and to the left, the code might look like this:

	createArrow(400, 300, 45);

The **direction** parameter is measured in degrees, and turns clockwise as the value goes up. The value 0 is when the arrow is pointing straight up.

You can also create an arrow with a tail bent at a right angle. For that you use **createAngledArrow()**. It looks slightly different from **createArrow()**:

	createAngledArrow(x, y, direction, branchDirection);

The code works the same as a normal arrow, with the exception of the **branchDirection** parameter. You'd think it would also be measured in degrees, but it is not. There are two possible values: "left" and "right". The best way to tell which one to use goes like this: When the arrow is pointed up, the **branchDirection** value will angle the tail in the direction you specified. After the tail is angled, the arrow rotates according to the **direction** parameter, so if you have the arrow pointed down (**direction** = 180), then the **branchDirection** is essentially flipped.

Another important thing to note going further is that you can use the words "left" and "right" without quotes in the compilation, because CCL stores them as **horizontal_dir** values.

### Ladders

Making ladders is extremely simple, using the **createLadder()** function. Syntax looks like this:

	createLadder(height, x, y);

There is no width value because all ladders are 80px wide. So if I wanted to make a 500px tall ladder, placed at **[700, 240]**, the code would look like this:

	createLadder(500, 700, 240);

### Stands

Making stands is unfortunately not so simple. You need to use a lot of parameters to get a stand up. Nonetheless, you use the **createStand()** function. The syntax looks like this:

	createStand(x, y, itemArray, priceArray, topText, bottomText, direction);

There are a lot of variables here, so I'll break them down. **x** and **y** are obvious. **itemArray** is an array of numbers. You will put a list of **Item IDs** in here (For a full list of items and their IDs, go to the Items section at the bottom of this page). **priceArray** is the same as **itemArray**, but instead lists the price of each item. The lengths of both lists should be the same, or there might be transaction problems. **priceArray** is also a list of numbers, where each number is a price in cents, so 150 will be $1.50. [**Tip For Gamebreakers**: Infinite Money Glitch: Try making certain items have a negative price value. I've never tried it before!]
**topText** and **bottomText** are both text values surrounded by quotes. The **topText** is the name of the stand (think of a brand name), and the **bottomText** is the text on the bottom of the stand (think of a slogan, or a short description). Lastly, the **direction** is a horizontal_dir value ("left" or "right"), which tells the game which direction the stand manager should trade in. The creeper looks and serves in the direction you specify here, and if somehow a creeper comes in from the other direction, the creeper will teleport to the other side (I think...).

Finally, with all of that out of the way, here's an example. If I wanted to create a stand at ground level (100px) and 50px from the right, serve to the left, sell TNT, Bombs, and Tacos for $50, $35, and $1.50 respectively, has a name of "DYNAMITE TACOS", and has a description of "GURANTEED TO BLOW YOU AWAY!"..., the code would look like this:

	createStand(window.innerWidth - 50, 100, [9, 1, 0], [5000, 3500, 150], "DYNAMITE TACOS", "GURANTEED TO BLOW YOU AWAY!", left);

Big function, huh? Another thing to keep in mind is that a creeper automatically spawns to man the stand. When doing so, the game uses the **summonCreepers()** function, and calls the stand's ID inside the **standManning** parameter in that function. This is why the parameter exists.
If you ever need to summon the creeper manually (how much have you broken the game at this point?), don't guess the creeper's x coordinate. Use **standX()** instead, but only if you know the stand's ID number. For example, instead of **summonCreepers(1, _1000_, 100, 0)**, do **summonCreepers(1, _standX(0)_, 100, 0)**. Stand IDs start at 0 and increment for every stand placed, so the first stand has an ID of 0, the second is ID 1, and so on.

### Fans

Fans are the easiest thing to make in Stupid Creeper Simulator, using **createFan()**, it has a selfexplanatory syntax:

	createFan(x, y);

An important thing to remember, is that a fan is 300px wide, and 20px tall.

### Other Functions

CCL is a very basic language, but for those who like to destroy games with an iron fist, I'll expose something for you. The functions I've demonstrated above are not the only ones you can execute. I intentionally designed the compiler to allow the execution of **any function used in the game**. You can call certain game processes out of order and mess with the game structure, and so much more! If you need a complete list of functions the game uses, here you go:

"faviconUpdate",
"lookAround",
"moveToCoordinates",
"moveFrame",
"clear",
"elementDisplayState",
"getStyleColor",
"standX",
"getMoneyString",
"removePXfromStyle",
"flipBoolDisplayValue",
"cycle",
"cycle2",
"cycle3",
"updateBlockPlacement",
"getClosestBlock",
"implyHigherY",
"getClosestBlockOffset",
"getBPGX",
"detectSelected",
"limitStringToNumbers",
"fixAmountInput",
"changeAmountInput",
"junpCheck",
"ladderFrameC",
"lookAtDestination",
"summonCreepers",
"moveCharacterX",
"updateCharacterPos",
"moveCreeperX",
"swapFrame",
"removeTradeElement",
"changePreStandCheck",
"updateVerticalOffset",
"forceResetLadderC",
"updateCreeperPos",
"openStandInventory",
"updateInventory",
"updateItems",
"updateStandItems",
"getColorFromRarity",
"changeHeldItem",
"updateMoneySpan",
"updateSelectedItemImg",
"addItemToInventory",
"removeItemFromInventory",
"buyItem",
"ladderFrame",
"faceJumb",
"createBlock",
"updateBlockPos",
"updateLadderPos",
"updateSignPos",
"updateArrowPos",
"updateStandPos",
"updateFanPos",
"updateTNTY",
"updateBoxes",
"explode",
"summonExplosionParticle",
"explosionFrame",
"boundingBoxCheck",
"updateCharacterStandSquare",
"jump",
"jumb",
"gravityFrame",
"gframe2",
"blocksCheck",
"vertFrame",
"fall",
"fallC",
"jumpC",
"jumbC",
"gravityFrameC",
"gframe2C",
"vertFrameC",
"blocksCheckC",
"updateCratePos",
"clickedGuide",
"detectNearTNTs",
"fixMouseX",
"updateMouseClicker",
"decorDotsForFan",
"updateDot",
"placeCrate",
"placeBigCrate",
"placeDoubleBigCrate",
"placeTNT",
"place10xTNT",
"place100xTNT",
"place1000xTNT",
"deleteTNT",
"delete10xTNT",
"delete100xTNT",
"delete1000xTNT",
"createSign",
"createArrow",
"createAngledArrow",
"createLadder",
"createStand",
"createFan",
"removeFloor",
"rotateFanBlades"

You can find this list as an array called **validFunctionList** in the source code. I won't divulge the syntax every function uses, but the source code has the parameters listed for you. If you want to do some digging, and find out how all of my algorithms work, you can manipulate the game to do whatever you please!

## Items List

There aren't a lot of items in SCS, and not a lot actually do anything, but here is a list of every item in the game, its ID, display name, rarity, and texture file name:

* ID 0
>* Name: "Taco"
>* Rarity: "common"
>* Texture Source: "assets/items/taco.png"
* ID 1
>* Name: "Bomb"
>* Rarity: "uncommon"
>* Texture Source: "assets/items/bomb.png"
* ID 2
>* Name: "Tennis Ball"
>* Rarity: "common"
>* Texture Source: "assets/items/tennis_ball.png"
* ID 3
>* Name: "debug:dollar_bill"
>* Rarity: "common"
>* Texture Source: "assets/items/dollar_bill.png"
* ID 4
>* Name: "debug:double_dollar_bill"
>* Rarity: "common"
>* Texture Source: "assets/items/dollar_bill2.png"
* ID 5
>* Name: "debug:triple_dollar_bill"
>* Rarity: "common"
>* Texture Source: "assets/items/dollar_bill3.png"
* ID 6
>* Name: "Crate"
>* Rarity: "common"
>* Texture Source: "assets/items/crate.png"
* ID 7
>* Name: "Big Crate"
>* Rarity: "common"
>* Texture Source: "assets/items/big_crate.png"
* ID 8
>* Name: "Super Big Crate"
>* Rarity: "common"
>* Texture Source: "assets/items/double_big_crate.png"
* ID 9
>* Name: "TNT"
>* Rarity: "common"
>* Texture Source: "assets/items/tnt.png"
* ID 10
>* Name: "TNT 10x"
>* Rarity: "uncommon"
>* Texture Source: "assets/items/10xtnt.png"
* ID 11
>* Name: "TNT 100x"
>* Rarity: "rare"
>* Texture Source: "assets/items/100xtnt.png"
* ID 12
>* Name: "TNT 1000x"
>* Rarity: "super_rare"
>* Texture Source: "assets/items/1000xtnt.png"