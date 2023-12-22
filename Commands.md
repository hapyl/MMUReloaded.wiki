# Commands

A list of all plugin commands with a description.

About arguments:

- ```<>``` required argument.
- ```[]``` optional argument.
- If an argument is separated by a `,` (comma), it means that there are multiple arguments that do the same thing.
- If an argument is separated by a `|` (pipe), it means that there multiple arguments which do different things.
- In argument description, `[]` means a command without arguments.
- If an arguments contains `...` at the end of the name, it means there can be multiple arguments.

*All commands default permissions to **OP**erators, unless stated otherwise.*

### Action

###### Allows performing player-specific actions.

> /action &lt;action&gt; [player]

Available actions:

- `sit`: makes player sit.
- ~~`lay`: makes player lay down.~~
- `swing_hand`: makes player swing their main hand.
- `swing_off_hand`: makes player swing their offhand.
- `player`

---

### Activity

###### Allows toggling global activities.

> /activity &lt;activity&gt;

Available activities:

- `[]`: Opens the activity GUI.
- `water_flowing`: When enabled, water will not flow.
- `lava_flowing`: When enabled, lava will not flow.
- `block_update`: When enabled, blocks won't cause updates; Powders won't fall, support required blocks won't break,
  etc.
- `block_falling`: When enabled, powder blocks won't fall.

---

### Back

###### Returns players to their previous location.

> /back

---

### Bounding Box

###### Allows drawing a bounding box between two locations to visualize the blocks.

The bounding box:

- has a limit of 48&ast;48&ast;48
- the first corner is **always** ```min(x, y, z)```
- the second corner is **always** ```max(x, y, z)```

> /boundingbox [argument]

Aliases:

- `bb`

Arguments:

- `clear`: clears the bounding box.
- `pos1`, `1`: sets the first position. (At your target block)
- `pos2`, `2`: sets the second position. (At your target block)
- `execute`: Generates a `execute` command to test for entities within the bounding box area. *Follows the corner
  pattern.*
- `spigot`: Generates 6 coordinates separated by a comma. *Follows the corner pattern.*

Screenshots:
![Bounding Box](https://i.imgur.com/sCUR5Ul.png)

---

### Tags

###### Allows testing if a material is in a minecraft tag.

Tags are collection of blocks; `#tag` in F3 debug.

> /tag &lt;tag&gt; [material]

Arguments:

- `tag`: A list of registered tags.
- `material`: If provided, a response will be generated to check if the material is in the given tag.

---

### Calculate

###### Allows performing simple calculations.

> /calculate &lt;expression&gt;

Aliases:

- `calc`
- `eval`

Supported operations:

- `+`: additions.
- `-`: additions.
- `-`: multiplications.
- `/`: division.
- `^`: power of.
- `%`: modulo.
- `sqrt`: square root.
- `sin`: sine. (In degrees)
- `cos`: cosine. (In degrees)
- `tan`: tangent. (In degrees)

Additional information:

- `pi`: Will be replaced with ```Math.PI```.
- `e`: Will be replaced with ```Math.E```.

![Calculate](https://i.imgur.com/XB4FVgu.png)

---

### Relative

###### Calculates the coordinates between two points for relative teleportation.

> /relative [center, c]

Arguments:

- `center`, `c`: Whenever to center you current location.

---

### Candle

###### Opens the candle selection GUI.

> /candle

![Candle GUI](https://i.imgur.com/wIXsP1y.png)
![Red candle next to the white candle](https://i.imgur.com/KAvztui.png)

---

### Center

###### Centers the player on their current block.

> /center

---

### Color

###### Allows clearing and coloring leather armor.

> color [hex]

Arguments:

- `[]`: Clears the color of held item.
- `hex`: A color in `#hex` format. May or may not include `#`.

---

### Command Block Preview

###### Allows toggling the command block preview feature.

> /commandblockpreview

Aliases:

- `preview`
- `cbp`

*See*: [Command Block Preview Feature](https://github.com/hapyl/MMUReloaded/wiki/Command-Block-Preview).

---

### Delete

###### Deletes the given entity type from existence.

> /delete <entity> [radius]

Arguments:

- `entity`: The entity type to delete.
- `radius`: The radius to remove in. *Defaults to 5.*

---

### Designer

###### Allows creating a GUI designer container, instead of using chests.

> /designer [size|player]

Arguments:

- `[]`: Opens your current designer.
- `size`: A size of new designer.

*Creating a new designer will replace the existing one!*

- `player`: Opens a given player's designer.

*You cannot modify others' designers.*

---

### Armor Stand Editor

###### Opens the Armor Stand Editor for the closest armor stand.

> /editstand

Aliases:

- `stand`
- `es`

*See*: [Armor Stand Editor Feature](https://github.com/hapyl/MMUReloaded/wiki/Armor-Stand-Editor)

---

### Entity Removal

###### Toggles entity removal mode.

In this mode, entities you punch will instantly disintegrate.

Some entities, like `End Crystal` are forced to use this mode.

> /entityremoval

Aliases:

- `er`
- `removal`

---

### Fill Near

###### Basically a /replacenear world edit command.

It was added sometimes ago when Minecraft updated, but there was no working world edit yet.

> /fillnear &lt;radius&gt; &lt;to|from&gt; [to]

Arguments:

- `radius`: Radius to fill in.
- `to`: What block to fill with.
- `from`: If present, the command will replace the `from` with `to`.

---

### Find Empty Command Blocks

###### Checks all *loaded* chunks for empty commands blocks.

> /findemptycommandblocks [show|clear]

Arguments:

- `[]`: Initiates a search in *loaded* chunks.
- `show`: Shows all currently known empty command blocks.
- `clear`: Clears all currently known empty command blocks.

---

### Fix Tree Orientation

###### Fixes all trees to use a 'Wood' variant.

Changes all tree blocks in a radius to face up and use a 'Wood' variant.

> /fixtreeorientation &lt;radius&gt;

Aliases:

- `fixtrees`

Arguments:

- `radius`: Radius to fix in.

---

### Game

###### Allows starting and playing a mini-mini game.

> /game &lt;game&gt;

*See*: [Games (Soon!)]()

---

### Game Mode

###### A shortcut for /gamemode command.

> /gm &lt;gamemode&gt;

Arguments:

- `gamemode`: A game mode to change to.
    - Valid game modes:
        - Survival: `survival`, `0`, `s`
        - Creative: `creative`, `1`, `c`
        - Adventure: `adventure`, `2`, `a`
        - Spectator: `spectator`, `3`, `sp`

---

### Hat

###### Allows putting held item on your head.

> /hat

---

### Item

###### Allows creating semi-complicated items.

> /getitem &lt;item|help|self,_&gt; [modifier...]

Aliases:

- `i`

Arguments:

- `item`: Item id.
- `help`: Displays the help for the command.
- `self, _`: Modify the held item with the given modifiers.
- `modifier`: Modifiers to apply to the item.

Modifiers:

- There can be multiple modifiers.
- Modifiers must be between `(` and `)`.
- Valid modifiers:
    - `enchant`:
        - Applies an enchantment to the item.
        - Name and level must be separated by a `:`.
        - Examples:
            - `enchant(sharpness:2)`
            - `enchant(knockback:69, punch:420)`
    - `lore`:
        - Adds the lore to the item.
        - Multiple lines can be separated by a `,`.
        - Examples:
            - `lore(First line, &bSecond line,, /\ Empty Line)`
            - ![Lore](https://i.imgur.com/CQ7Of4l.png)
    - `name`:
        - Changes the item's name.
        - Examples:
            - `name(&6dor)`
            - ![Name](https://i.imgur.com/dB9ipij.png)
    - `nbt`:
        - Modifies the items `tag` nbt.
        - Examples:
            - `nbt(CustomId: "id", List: [1, 2, 3])`
            - ![Nbt](https://i.imgur.com/3oDTevq.png)
    - `smart`:
        - Adds smart lore to the item.
        - Smart lore wraps lines automatically.
        - Examples:
            - `smart(Sets the smart lore to an item. Smart lore is so smart, it will wrap automatically.)`
            - ![Smart Lore](https://i.imgur.com/OGUkD2t.png)

---

### Item Creator

###### Opens the item creator.

> /itemcreator

Aliases:

- `ic`
- `createItem`
- `create`

*See*: [Item Creator Feature (Soon!)]()

---

### Line of Sight

###### Displays information about the target block.

> /los

![Los](https://i.imgur.com/Dac0uuc.png)

---

### Lock

###### Allows locking and unlocking containers.

> /lock [key]

Arguments:

- `[]`: Either unlocks the container or locks it with a random key.
- `lock`: Either unlocks the container or locks it with a given key.

---

### Undo

###### Undoes MMU actions.

> /mmuundo [deep]

Aliases:

- `mu`

Arguments:

- `[]`: undoes the last actions.
- `deep`: undoes the given number of actions.

---

### NBT

###### Allows reading and writing NBTs to an item.

This only reads and writes into `tag` nbt of the item.

> /nbt [path, nbt]

Arguments:

- `[]`: Gets all the nbt of the item.
- `path`: Shows the nbt at the given path.
- `nbt`: Sets the nbt to the item.

---

### Night Vision

###### Toggles night vision.

> /nightvision

Aliases:

- `nv`

---

### Id

###### Gets the numeric (legacy) Id of the item.

> /id

If an item is held, the ID of the held item will be displayed; Otherwise the target block's id will be displayed.

*This only works with legacy items/blocks.*

---

### Open Inventory

###### Opens an online player's inventory.

> /openinventory [player]

Aliases:

- `invesee`
- `openinv`

Arguments:

- `[]`: Opens your own inventory.
- `player`: Opens an inventory of the given player.

![Invsee](https://i.imgur.com/RSuXNhj.png)

---

### Packet

###### Sends a 'fun' packet to a player.

> /playerpacket &lt;packet&gt; [player]

Aliases:

- `pk`

Arguments:

- `packet`: Packet to send.
    - Valid packets:
        - `start_raining`: Stars the rain.
        - `end_raining`: Ends the rain.
        - `show_credits`: Shows the Minecraft credits.
        - `show_welcome_screen`: Shos the Minecraft Demo screen.
        - `tell_how_to_move`: Sends a chat message about movement.
        - `tell_how_to_jump`: Sends a chat message about jumping.
        - `tell_how_to_open_inventory`: Sends a chat message about opening inventory.
        - `tell_demo_is_over`: Sends a chat message about demo being over.
        - `show_respawn_screen`: Shows the respawn screen.
- `player`: Player to send the packet to. If empty, the packet will be sent to yourself.

---

### Particles

###### Displays a particle above your head.

> /particles &lt;particle&gt; [amount] [xOffset] [yOffset] [zOffset] [speed]

Aliases:

- `previewParticle`
- `pp`

Arguments:

- `particle`: Particle name.
- `amount`: Number of particles to spawn.
- `xOffset`: X Offset.
- `yOffset`: Y Offset.
- `zOffset`: Z Offset.
- `speed`: Speed of the particle.

---

### Personal Time

###### Allows changing player's personal time.

> /personaltime [reset, add, remove, set, pause]

Aliases:

- `ptime`

Arguments:

- `reset`: Resets the player personal time.
- `add`: Adds the personal time.
- `remove`: Removes the personal time.
- `set`: Sets the personal time.
- `pause`: Pauses the personal time.

---

### Personal Weather

###### Allows changing player's personal weather.

> /personalWeather &lt;weather&gt;

Aliases:

- `pweather`

Arguments:

- `clear`: Resets the personal weather, syncing it to the world weather.
- `downfall`: Sets the personal weather to downfall.
- `clear`: Sets the personal weather to clear.

---

### Ping

###### Displays players ping latency.

> /ping [player]

Arguments:

- `[]`: Shows your ping.
- `player`: Shows the given player's ping.

---

### Raw

###### Displays a raw representation of a colored string.

Used to check how the string will see when colored.

> /raw [slot|strings...] [strings...]

Arguments:

- `slot`: Display slot.
    - Valid slots:
        - `chat`: Displays the string in chat.
        - `actionbar`: Displays the string in the actionbar.
        - `title`: Displays the string in the title.
        - `subtitle`: Displays the sting in the subtitle.
        - `title_and_subtitle`: Displays different strings in the title and subtitle.
- `stings`: Stings to color.

Special Cases:

- When using `title_and_subtitle`, a string requires to be separated by a `;`.

> /raw title_and_subtitle Title here ; Subtitle here

---

### Roll

###### Throws a die that rolls a number between 1 and 6.

> /roll

Aliases:

- `dice`

Cooldown: **2s**

![A die rolled 5](https://i.imgur.com/fF4GQdG.png) ![A die rolled 6](https://i.imgur.com/gH93hvb.png)

---

### Search

###### Allows searching items matching the input.

Opens a GUI with all matching items.

> /search &lt;query&gt;

Arguments:

- `query`: Query to search for.

![Search](https://i.imgur.com/JhNUniK.png)

---

### Self Teleport

###### Allows teleporting a given player to yourself.

> /self &lt;player&gt;

Arguments:

- `player`: Player to teleport to you.

---

### Sight Block

###### Allows changing the target block.

> /sightblock &lt;block&gt; [-shift] [shiftAmount]

Arguments:

- `block`: Block to replace with.
    - Supports block data:
        - `/sb chest[facing=west]`
        - Sets the target block to a chest that is facing west.
        - *For now, you have to know (or guess) the block data. Working on tab completes.*
- `shift`: A shift of block placement. Must be prefixed with a `-`.
    - Valid shifts:
    - `up`: Shifts the target block to above.
    - `down`: Shifts the target block to below.
    - `north`: Shifts the target block to north.
    - `south`: Shifts the target block to south.
    - `west`: Shifts the target block to west.
    - `east`: Shifts the target block to east.
- `shiftAmount`:
    - Number of blocks to shift. Defaults to 1.

---

### Sound

###### Allows playing the sound to yourself or everyone.

This uses Spigot sound naming.

> /sound &lt;sound&gt; [pitch] [receivers]

Arguments:

- `sound`: A sound to play.
- `pitch`: Pitch of the sound. Defaults to 1.
- `receivers`: Receivers of the sound.
    - Valid receivers:
        - `self`: Plays the sound to yourself. Default.
        - `all`: Plays the sound to evey online player.

---

### Spawn

###### Spawns a given entity.

> /spawn &lt;entity&gt; [amount]

Arguments:

- `entity`: Entity to spawn.
- `amount`: Number of entities to spawn. Defaults to 1.

---

### Special Blocks

###### Opens a special blocks GUI.

> /special

Aliases:

- `special`
- `blocks`

*See*: [Special Blocks Feature](https://github.com/hapyl/MMUReloaded/wiki/Special-Blocks)

---

### Speed

###### Allows changing your walking or flying speed.

> /speed &lt;speed, type, reset&gt; [speed] [player]

Arguments:

- `speed`: A new speed value. Must be between `0-1`.
- `type`: Type of the speed.
    - Valid types:
    - `walking`: Walking speed. Defaults to 0.2.
    - `flying`: Flying speed. Defaults to 0.1.
- `player`: Player to change speed for.

---

### State Changer

###### Gets the state changer item.

State changer allows manipulating blocks, just like the debug stick, but better.

> /statechanger

There are a **lot** of blocks, and a lot of them have different block data, here's an example of a Slab:

![State Changer GUI](https://i.imgur.com/ZgwJZLl.png)

---

### Teleport Command

###### A shortcut for a teleport command.

> /> &lt;player&gt;

Arguments:

- `player`: Player name.
    - This will attempt to find a player, even if the name is not exact, meaning `> h` will attempt to teleport to the
      player with a name that starts with `h`.

---

### Trim

###### Enter a trim editor or change the trim directly.

> /trim [pattern] [material]

*See*: [Trim Editor Feature](https://github.com/hapyl/MMUReloaded/wiki/Trim-Editor)

Arguments:

- `[]`: Opens a trim editor.
- `pattern`: Pattern of the trim.
- `material`: Material of the trim.

---