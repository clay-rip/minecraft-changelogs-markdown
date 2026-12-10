# Minecraft 26.4.1 Release Candidate 1

Today we're shipping a release candidate for 26.4.1! We're addressing issues found after the release of Deep Freeze. If no further critical issues are found, this will be the version we ship for the full hotfix release.

Happy mining!

## Changes

-   Worlds over 5GB in size can now be uploaded to Realms

---

# Minecraft 26.4 Release Candidate 2

Today we're shipping the second release candidate for 26.4, the Deep Freeze game drop! If no critical issues are found, this will be the version we ship for the full release on December 8.

Happy mining!

## Fixed bugs in 26.4 Release Candidate 2

-   [MC-313023](https://bugs.mojang.com/browse/MC-313023) - The player can break blocks faster than intended by briefly releasing the left mouse button before starting to break each block

---

# Minecraft 26.4 Release Candidate 1

Today we're shipping the first release candidate for 26.4, the Deep Freeze game drop! We've fixed a few more bugs, and if no critical issues are found, this will be the version we ship for the full release.

Happy mining!

## Technical Changes

-   The Data Pack version is now 129.0

## Data Pack Version 129.0

### Dispense Behavior Types

**Changed `minecraft:shoot_projectile`**

The `uncertainty` and `power` float fields have been changed to only accept values between `0` and `128`

## Fixed bugs in 26.4 Release Candidate 1

-   [MC-313660](https://bugs.mojang.com/browse/MC-313660) - Breaking a straw bed now plays the `block.straw_bed.break_leave` sound event instead of `block.straw_bed.break`
-   [MC-313701](https://bugs.mojang.com/browse/MC-313701) - The server becomes unresponsive and eventually crashes when dispensers shoot projectiles with very high power

---

# Minecraft 26.4 Pre-Release 3

Is there any better way to kick off the week than with another pre-release? The third pre-release for Deep Freeze is here! We're continuing our work on bug fixes and improvements as we get closer to the full release.

Happy mining!

## Fixed bugs in 26.4 Pre-Release 3

-   [MC-312690](https://bugs.mojang.com/browse/MC-312690) - Chest minecarts, hopper minecarts, chest boats, and chest rafts drop their contents when destroyed when the `entity_drops` game rule is set to false
-   [MC-313321](https://bugs.mojang.com/browse/MC-313321) - Keyboard-focused villager trades don't show the enchantments of enchanted books in their tooltips
-   [MC-313324](https://bugs.mojang.com/browse/MC-313324) - Dispensers can till dirt from below using the `transform_block` dispense behavior, unlike players
-   [MC-313348](https://bugs.mojang.com/browse/MC-313348) - Attribute effects in the location-based effects of sulfur cube archetypes don't update when sulfur cubes move
-   [MC-313533](https://bugs.mojang.com/browse/MC-313533) - Withers below half health can be hit by ice balls
-   [MC-313579](https://bugs.mojang.com/browse/MC-313579) - The narrator reads resolved entity selectors in chat messages while the "Only Show Secure Chat" option is enabled
-   [MC-313581](https://bugs.mojang.com/browse/MC-313581) - The narrator doesn't narrate the labels of multiline text inputs in dialogs
-   [MC-313582](https://bugs.mojang.com/browse/MC-313582) - The narrator reads out the formatting codes of the End poem
-   [MC-313583](https://bugs.mojang.com/browse/MC-313583) - The narrator doesn't read the "Never open links from people that you don't trust!" warning on link confirmation screens
-   [MC-313586](https://bugs.mojang.com/browse/MC-313586) - The narrator doesn't read the selected game mode in the game mode switcher
-   [MC-313609](https://bugs.mojang.com/browse/MC-313609) - Players are disconnected when applying bone meal to the upper half of a small dripleaf
-   [MC-313662](https://bugs.mojang.com/browse/MC-313662) - The ender pearl cooldown incorrectly triggers when mounting a cushion while holding an ender pearl
-   [MC-313674](https://bugs.mojang.com/browse/MC-313674) - Players are disconnected when attempting to generate structures using jigsaw blocks that reference missing target pools
-   [MC-313695](https://bugs.mojang.com/browse/MC-313695) - Map textures are never freed from VRAM because their texture view is never closed
-   [MC-313700](https://bugs.mojang.com/browse/MC-313700) - Thorns activates when ice balls are fully blocked by shields

---

# Minecraft 26.4 Pre-Release 2

It's Friday! To celebrate the weekend, we're releasing the second pre-release for 26.4: Deep Freeze! This time around, we've been busy fixing bugs, with a new data pack tag added for good measure. We're now one step closer to release!

Happy weekend mining!

## Technical changes

-   The Data Pack version is now 128.2

## Data Pack Version 128.2

### Block Tags

-   Added `#wall_side_shape_override` - all blocks which should use their base shape instead of their collision shape for how a wall's sides should look

## Fixed bugs in 26.4 Pre-Release 2

-   [MC-181541](https://bugs.mojang.com/browse/MC-181541) - Using flint and steel, lily pads, or fire charges while facing a block at the height limit doesn't show a warning and causes the player's arm to swing
-   [MC-216719](https://bugs.mojang.com/browse/MC-216719) - Water buckets can be used above and below the Nether
-   [MC-297931](https://bugs.mojang.com/browse/MC-297931) - Fireballs do not despawn when crossing a certain height, unlike wind charges
-   [MC-310822](https://bugs.mojang.com/browse/MC-310822) - The `whack` and `stab` animation types look identical when holding a map in first person mode
-   [MC-310823](https://bugs.mojang.com/browse/MC-310823) - The `whack` and `stab` animation types look identical when holding a crossbow in first person mode
-   [MC-311450](https://bugs.mojang.com/browse/MC-311450) - `block_transformer` item components with `random_block_provider` block state providers sometimes cycle through every specified block
-   [MC-311518](https://bugs.mojang.com/browse/MC-311518) - `copyTextureToTexture` passes the width and height coordinates instead of `sourceX + width` and `sourceY + height`
-   [MC-311547](https://bugs.mojang.com/browse/MC-311547) - The `whack` and `stab` animation types look identical when holding nothing in first person mode
-   [MC-311681](https://bugs.mojang.com/browse/MC-311681) - Dispensers can remove TNT from primed sulfur cubes
-   [MC-312844](https://bugs.mojang.com/browse/MC-312844) - Walls below honey blocks don't become tall, unlike walls below slime blocks
-   [MC-312887](https://bugs.mojang.com/browse/MC-312887) - Straw beds don't play their breaking sound when broken by a fluid
-   [MC-313113](https://bugs.mojang.com/browse/MC-313113) - The game crashes when copying too much text
-   [MC-313125](https://bugs.mojang.com/browse/MC-313125) - The cursor disappears and cannot be used after pressing the up/down arrow keys in the sign editing UI
-   [MC-313183](https://bugs.mojang.com/browse/MC-313183) - Glowing falling blocks have a darker outline that changes shade with each face's direction
-   [MC-313251](https://bugs.mojang.com/browse/MC-313251) - Pressing the debug key bind that toggles advanced tooltips in the "Items" tab of the statistics menu doesn't update tooltips until the screen is reopened
-   [MC-313288](https://bugs.mojang.com/browse/MC-313288) - The texture of Steve's face is outdated in the Spectator mode hotbar icons
-   [MC-313300](https://bugs.mojang.com/browse/MC-313300) - Pigs and striders regain their speed boosts after reloading the world
-   [MC-313302](https://bugs.mojang.com/browse/MC-313302) - Icicles use the light blue map color instead of the ice map color, unlike other ice blocks
-   [MC-313303](https://bugs.mojang.com/browse/MC-313303) - Sculk sensors aren't activated upon retrieving music discs from jukeboxes with chests above them
-   [MC-313305](https://bugs.mojang.com/browse/MC-313305) - The "Open/Close Inventory" key bind fails to close the inventory after closing the overlapping recipe book with the Escape key after searching
-   [MC-313307](https://bugs.mojang.com/browse/MC-313307) - Unfinished player reports aren't saved as drafts when you're disconnected after clicking the "Continue Editing" button
-   [MC-313317](https://bugs.mojang.com/browse/MC-313317) - The narrator doesn't read the online statuses of friends in the friends menu
-   [MC-313329](https://bugs.mojang.com/browse/MC-313329) - Jigsaw pieces rejected by their corner constraints prevent other pieces from generating in their place
-   [MC-313331](https://bugs.mojang.com/browse/MC-313331) - Silent ice balls play their impact sounds
-   [MC-313332](https://bugs.mojang.com/browse/MC-313332) - Silent camels and camel husks play their recovery sounds when recovering from dashes
-   [MC-313343](https://bugs.mojang.com/browse/MC-313343) - Pushing sulfur cubes with the cold archetype plays their hit sound instead of their push sound
-   [MC-313398](https://bugs.mojang.com/browse/MC-313398) - Breaking furnaces that have stored recipes which aren't cooking recipes disconnects players
-   [MC-313449](https://bugs.mojang.com/browse/MC-313449) - The game crashes when placing speleothems on non-speleothem blocks added to the `#speleothems` tag
-   [MC-313464](https://bugs.mojang.com/browse/MC-313464) - The sounds of throwing ice balls are controlled by the "Friendly Mobs" sound category instead of "Players"
-   [MC-313483](https://bugs.mojang.com/browse/MC-313483) - Splash and bubble particles now always appear at the player's feet when in contact with water
-   [MC-313484](https://bugs.mojang.com/browse/MC-313484) - The game crashes when a `randomized_int` block state provider samples an out of range integer value
-   [MC-313531](https://bugs.mojang.com/browse/MC-313531) - The narrator says that left-clicking items while holding bundles places the bundles, rather than storing the items in them
-   [MC-313537](https://bugs.mojang.com/browse/MC-313537) - Failed `/effect` commands report zero targets when used on non-living entities

---

# Minecraft 26.4 Pre-Release 1

The first pre-release for 26.4: Deep Freeze has arrived! We're hard at work squashing bugs, making improvements, and putting the final icy touches on the update ahead of release. Pre-releases don't follow the usual Tuesday snapshot schedule, so stay frosty! You never know when the next update might come sliding in.

Happy mining!

## Changes

-   Interacting with entities using an item will now correctly apply the item's use cooldown
-   Lowered break sound volume for several ice blocks
-   Major improvements have been made to the speed and reliability of Realms world upload & download
-   Improved the reliability and speed of friend requests
-   When friends-only chat is enabled by Xbox settings, a prompt will now show when chat is open

## Technical Changes

-   The Data Pack version is now 128.1
-   Commands issued through server console are now rejected while the server is starting

## Data Pack Version 128.1

### Changed `minecraft:tooltip_display` Data Components

-   Added a new field `split_lines` that allows items to opt out of the new tooltip line splitting and word-wrapping behavior (default: `true`)

### Changed `upscale` Density Function

-   Upscaling changed axis order from Z,X,Y to X,Z,Y.

## Fixed bugs in 26.4 Pre-Release 1

-   [MC-133992](https://bugs.mojang.com/browse/MC-133992) - Wither skeletons and blazes do not spawn in fortresses generated before 1.13
-   [MC-148293](https://bugs.mojang.com/browse/MC-148293) - Closed captions aren't shown without a sound device
-   [MC-215831](https://bugs.mojang.com/browse/MC-215831) - You cannot trade with wandering traders while holding villager spawn eggs
-   [MC-226684](https://bugs.mojang.com/browse/MC-226684) - Pausing the game while drawing a bow causes the arrow to be fired
-   [MC-243106](https://bugs.mojang.com/browse/MC-243106) - The sounds of using flint and steel or fire charges on creepers are controlled by the "Hostile Mobs" sound category instead of "Players"
-   [MC-310211](https://bugs.mojang.com/browse/MC-310211) - The game crashes when a button with scrolling text is outside the game window in a non-scrollable menu
-   [MC-310341](https://bugs.mojang.com/browse/MC-310341) - Pausing the game while drawing a bow causes the bow to get fully drawn
-   [MC-311681](https://bugs.mojang.com/browse/MC-311681) - Dispensers can remove TNT from primed sulfur cubes
-   [MC-312049](https://bugs.mojang.com/browse/MC-312049) - Armor trims z-fight when rendered on held items
-   [MC-312194](https://bugs.mojang.com/browse/MC-312194) - Changing post effects can disconnect the player with a `ConcurrentModificationException`
-   [MC-312206](https://bugs.mojang.com/browse/MC-312206) - When picking up an item, its shadow moves with it
-   [MC-312228](https://bugs.mojang.com/browse/MC-312228) - The closed captions for wax being applied or removed are still formatted incorrectly
-   [MC-312319](https://bugs.mojang.com/browse/MC-312319) - The closed caption for firing a crossbow attributes firing to the crossbow, while the one for firing a bow attributes it to the arrow
-   [MC-312340](https://bugs.mojang.com/browse/MC-312340) - The "Games Quit" statistic no longer increments when leaving the world
-   [MC-312433](https://bugs.mojang.com/browse/MC-312433) - The closed caption for throwing ice balls is inconsistent with the ones for other throwable items
-   [MC-312521](https://bugs.mojang.com/browse/MC-312521) - The `div` integer provider returns -2147483648 for -2147483648 / -1 instead of an error
-   [MC-312582](https://bugs.mojang.com/browse/MC-312582) - The count of the "All" tab in the other players menu excludes players that are offline
-   [MC-312670](https://bugs.mojang.com/browse/MC-312670) - The narrator doesn't read the messages on the backup, optimize world, and error screens
-   [MC-312695](https://bugs.mojang.com/browse/MC-312695) - The server sometimes crashes when a client accepts its code of conduct
-   [MC-312825](https://bugs.mojang.com/browse/MC-312825) - Dispensers consume the durability of flint and steel and play their clicking sound when facing a sulfur cube holding TNT while the `tnt_explodes` game rule is set to false
-   [MC-312832](https://bugs.mojang.com/browse/MC-312832) - Dispensers cannot give carved pumpkins or glowstone to sulfur cubes
-   [MC-312943](https://bugs.mojang.com/browse/MC-312943) - The sounds of dispensers filling bottles with honey from beehives or bee nests are controlled by the "Friendly Mobs" sound category instead of "Blocks"
-   [MC-313015](https://bugs.mojang.com/browse/MC-313015) - Blocks in the head slot of baby humanoid mobs render at full size, unlike helmets
-   [MC-313048](https://bugs.mojang.com/browse/MC-313048) - Any mouse button can be used to select the recipe book search field by clicking on the search icon
-   [MC-313185](https://bugs.mojang.com/browse/MC-313185) - The additional vertical gap applied under item names in their tooltips was removed altogether
-   [MC-313204](https://bugs.mojang.com/browse/MC-313204) - The usage cooldown on spawn eggs doesn't prevent spawning baby mobs
-   [MC-313218](https://bugs.mojang.com/browse/MC-313218) - Players launched by wind charges experience a sudden drop in movement speed when taking damage
-   [MC-313244](https://bugs.mojang.com/browse/MC-313244) - Selecting inventory slots that contain items for the first time causes each item's tooltip to appear slightly later than it should
-   [MC-313271](https://bugs.mojang.com/browse/MC-313271) - The slot the mouse cursor is hovering over when opening the inventory can no longer be selected until the cursor is moved away and back
-   [MC-313273](https://bugs.mojang.com/browse/MC-313273) - The Creative mode inventory can no longer be scrolled when hovering over a tab
-   [MC-313274](https://bugs.mojang.com/browse/MC-313274) - Integer Y coordinates in commands are moved up by half a block
-   [MC-313275](https://bugs.mojang.com/browse/MC-313275) - The output order of elements in the `loot_context_requirements` data generator report is not stable
-   [MC-313278](https://bugs.mojang.com/browse/MC-313278) - Dispensers can brush dying armadillos
-   [MC-313280](https://bugs.mojang.com/browse/MC-313280) - Shields no longer block melee attacks from mobs or players holding snowballs
-   [MC-313290](https://bugs.mojang.com/browse/MC-313290) - `/rotate` no longer properly rotates mobs vertically
-   [MC-313298](https://bugs.mojang.com/browse/MC-313298) - Sulfur cubes with the cold archetype can convert water into frosted ice despite the `mob_griefing` game rule being set to false
-   [MC-313301](https://bugs.mojang.com/browse/MC-313301) - Boats accumulate fall distance at twice the actual rate
-   [MC-313306](https://bugs.mojang.com/browse/MC-313306) - Players who join while the "Other Players" menu is open aren't shown in its list
-   [MC-313320](https://bugs.mojang.com/browse/MC-313320) - Recipes in the recipe book lose their keyboard focus when clicked again
-   [MC-313324](https://bugs.mojang.com/browse/MC-313324) - Dispensers can till dirt from below using the `transform_block` dispense behavior, unlike players
-   [MC-313326](https://bugs.mojang.com/browse/MC-313326) - Dispensers don't use up or damage unstackable items when transforming blocks, unlike players
-   [MC-313327](https://bugs.mojang.com/browse/MC-313327) - The `shoot_projectile` dispense behavior deletes items that can't be shot instead of trying the next behavior
-   [MC-313330](https://bugs.mojang.com/browse/MC-313330) - Players launched by many explosions at once on multiplayer servers are teleported back for moving too quickly
-   [MC-313333](https://bugs.mojang.com/browse/MC-313333) - Silent turtles play their sand breaking and egg laying sounds when laying eggs
-   [MC-313341](https://bugs.mojang.com/browse/MC-313341) - Tags aren't shown in the tooltips of items in the Creative mode inventory when the tag search contains capital letters
-   [MC-313342](https://bugs.mojang.com/browse/MC-313342) - The game crashes when placing creaking hearts between non-log blocks added to the `#pale_oak_logs` tag
-   [MC-313344](https://bugs.mojang.com/browse/MC-313344) - The "Repeat Recipe/Trade" key bind doesn't work when set to a mouse button
-   [MC-313346](https://bugs.mojang.com/browse/MC-313346) - Wardens no longer get angry at players who break entities
-   [MC-313347](https://bugs.mojang.com/browse/MC-313347) - TNT minecarts explode after falling only two blocks
-   [MC-313348](https://bugs.mojang.com/browse/MC-313348) - Attribute effects in the location-based effects of sulfur cube archetypes don't update when sulfur cubes move
-   [MC-313358](https://bugs.mojang.com/browse/MC-313358) - Silent foxes play their teleporting sounds after eating chorus fruit
-   [MC-313359](https://bugs.mojang.com/browse/MC-313359) - Silent entities play sounds when certain status effects are applied to them
-   [MC-313360](https://bugs.mojang.com/browse/MC-313360) - Silent cushions play their placing sound when being placed
-   [MC-313361](https://bugs.mojang.com/browse/MC-313361) - Silent entities play the fire extinguishing sound when being extinguished
-   [MC-313362](https://bugs.mojang.com/browse/MC-313362) - Silent entities play the thorns damage sound when the thorns enchantment activates
-   [MC-313363](https://bugs.mojang.com/browse/MC-313363) - Silent zombies play turtle egg stomping sounds when stomping turtle eggs
-   [MC-313364](https://bugs.mojang.com/browse/MC-313364) - Silent zombies play door shaking and breaking sounds when breaking down doors
-   [MC-313365](https://bugs.mojang.com/browse/MC-313365) - Silent baby entities play eating sounds when feeding them golden dandelions
-   [MC-313366](https://bugs.mojang.com/browse/MC-313366) - Silent foxes play snow breaking sounds when stuck in snow after pouncing
-   [MC-313367](https://bugs.mojang.com/browse/MC-313367) - Silent withers play block breaking sounds when breaking blocks
-   [MC-313368](https://bugs.mojang.com/browse/MC-313368) - Silent entities play item pickup sounds when picking up items
-   [MC-313369](https://bugs.mojang.com/browse/MC-313369) - Silent entities play mace smashing sounds when performing smash attacks using maces
-   [MC-313370](https://bugs.mojang.com/browse/MC-313370) - Silent entities play totem activation sounds when using totems of undying
-   [MC-313371](https://bugs.mojang.com/browse/MC-313371) - Silent falling suspicious blocks play their breaking sounds when hitting the ground
-   [MC-313391](https://bugs.mojang.com/browse/MC-313391) - Approaching fish don't leave water splash trails over waterlogged blocks
-   [MC-313429](https://bugs.mojang.com/browse/MC-313429) - `ore_vein` material rules take exponential time per chunk with shared density functions
-   [MC-313435](https://bugs.mojang.com/browse/MC-313435) - The game crashes when a dispenser tries to dispense a block that can be stacked in the same block space and has a `place_block` dispense behavior
-   [MC-313446](https://bugs.mojang.com/browse/MC-313446) - Loot table groups with one child stop sequences when their child fails, unlike larger groups
-   [MC-313474](https://bugs.mojang.com/browse/MC-313474) - The game crashes when validating POIs when the `#villagers_can_sleep_on_bed` tag contains non-bed blocks
-   [MC-313490](https://bugs.mojang.com/browse/MC-313490) - Explosions no longer apply knockback to the player when taking explosion damage
-   [MC-313498](https://bugs.mojang.com/browse/MC-313498) - The game crashes when switching from Creative mode to Spectator mode with the "Survival Inventory" tab open and clicking certain slots
-   [MC-313499](https://bugs.mojang.com/browse/MC-313499) - `/debug function` now always throws a `ClassCastException`
-   [MC-313548](https://bugs.mojang.com/browse/MC-313548) - Decorated pots play their failed insertion animation when successfully inserting items into them

---

# Minecraft 26.4 Snapshot 10

We have now released 26.4 Snapshot 10, fixing a crash in the Multiplayer screen.

## Fixed bugs in 26.4 Snapshot 10

-   [MC-313265](https://bugs.mojang.com/browse/MC-313265) - The game crashes when scrolling through the multiplayer menu

---

# Minecraft 26.4 Snapshot 9

26.4 Snapshot 9 is here, bringing data-driven dispensers, Vulkan as the default graphics backend, and a new setting to fine-tune your fog. We've also made improvements to keyboard navigation and narration, alongside a few other tweaks and fixes!

Happy mining!

## Changes

-   Added a Repeat Recipe/Trade keybind that repeats the last recipe or trade used
-   Added a separate "Improved Fog" video setting that allows to control the Improved Fog feature independently of the "Improved Transparency" video setting
-   Vulkan is now the default graphics backend, rather than being randomized, and is no longer considered experimental

> **Developer's Note**: _The plan is to ship 26.4 with Vulkan graphics API being the default one unless any critical issues are discovered before the full release_

### A Separate "Improved Fog" Video Setting

-   Separated the "Improved Fog" video setting from the "Improved Transparency"
-   Turning it on together with the "Improved Transparency" will behave the same way as the previous Snapshot with "Improved Transparency" enabled: both sky and clouds will be blended into the terrain render distance fog
-   Turning it on without "Improved Transparency" will only blend the sky but not the clouds
-   You can now use "Improved Transparency" without "Improved Fog" if you don't like the effect
-   The performance impact of "Improved Fog" is minimal, but it may be noticeable on lower-end hardware
-   The setting is enabled by default
-   It is disabled on the "Fast" graphics preset and enabled on the "Fancy" and "Fabulous" graphics presets

### Minor Tweaks to Blocks, Items and Entities

-   The random boost time for using a Carrot or Warped Fungus on a Stick while riding a Pig or Strider respectively is now between 7 and 35 seconds

### Sounds

-   Fire and Soul Fire now use the extinguish sound as their block break sound, including when their supporting block is removed

### UI

-   Recipe Book tabs now show their category as a tooltip
-   Recipes in the Recipe Book are now highlighted when hovered or focused

**Friends**

-   Improved the reliability and speed of friend availability updates

### Accessibility

**Gameplay Screen Keyboard Navigation**

-   The Recipe Book can now be used with the keyboard
    -   Tab moves between the tab buttons, search box, filter button, recipes, and page buttons
    -   Enter/Space on a recipe places it in the crafting grid, and holding Shift places as many as possible
    -   Control + Enter on a recipe opens the popup of alternative recipes, like right-clicking
        -   The arrow keys move within the popup, and Escape or Tab closes it
    -   Repeating the last selected recipe has moved from Space and Enter to the new Repeat Recipe/Trade key (R by default), and holding Shift still places as many as possible
-   The Repeat Recipe/Trade key also repeats the last selected trade in the Villager and Wandering Trader screens
-   The Creative Inventory can now be used with the keyboard

**Gameplay Screen Narration**

-   The narrator now reads out the Recipe Book
    -   Recipes are narrated with their result and their column and row in the grid
    -   The tabs, search box, and filter button are narrated with their names
    -   The page buttons narrate the current page
    -   Recipes in the alternative recipes popup are narrated with their position, and the narrator mentions that Escape closes it
-   The narrator now reads out the Creative Inventory
    -   Tabs are narrated with their name and position
    -   Items are narrated with their column and row in the grid

## Technical Changes

-   The Data Pack version is now 128.0
-   The Resource Pack version is now 104.0

### Network Protocol

**Modified Login Protocol**

-   Changed encryption key establishment procedure

### Dedicated Server Properties

-   Added `key-rotation-period-seconds` field
    -   Determines the minimum duration after which server keys (used for establishing new connections) will be recreated
    -   If set to `0` a unique (i.e. ephemeral) key will be used for every connection
    -   Default value: 60

## Data Pack Versions 122.0 through 128.0

-   Dispense behaviors are now data-driven

### Commands

**Added support for local arguments in 2D coordinates**

-   Arguments in form of `^<left> ^<forwards>` are now accepted in commands that take 2D coordinates:
    -   Chunk coordinates in `forceload`
    -   `spreadplayers <center>`
    -   `worldborder center <pos>`
-   Only takes into account player rotation around Y axis (as opposed to interpreting that as `^<left> ^0 ^<forwards>` and casting to XZ plane)

### Dispense Behaviors

A new registry folder: `dispense_behavior`. Each file is a list of behaviors that describe a sequence of behaviors to attempt when dispensing an item. Unless otherwise noted, behaviors are tried in sequence until one succeeds.

Each entry has a `type` field specifying a dispense behavior type as described below, possibly with type-specific additional fields.

Vanilla entries:

-   `minecraft:armor_stand` - Used for Armor Stands
-   `minecraft:boat` - Used for all types of Boats, Chest Boats, Rafts and Chest Rafts
-   `minecraft:bone_meal` - Used for Bone Meal
-   `minecraft:brush` - Used for Brushes
-   `minecraft:carved_pumpkin` - Used for Carved Pumpkins
-   `minecraft:chest` - Used for Chests (note: only default Chests, not Trapped, Copper or other types of Chests)
-   `minecraft:default` - Used for any items without another specified behavior
-   `minecraft:default_projectile` - Used for all types of Arrows, all types of Eggs, Snow Balls and Ice Balls
-   `minecraft:dropper` - Used for all item types by Droppers
-   `minecraft:empty_bucket` - Used for empty Buckets
-   `minecraft:equipment` - Used for all types of equippables except Carved Pumpkins and Wither Skeleton Skulls
-   `minecraft:filled_bucket` - Used for all types of Buckets with any contents
-   `minecraft:fire_charge` - Used for Fire Charges
-   `minecraft:firework_rocket` - Used for all Firework Rockets
-   `minecraft:flint_and_steel` - Used for Flint & Steel
-   `minecraft:glass_bottle` - Used for empty Glass Bottles
-   `minecraft:glowstone` - Used for Glowstone Blocks
-   `minecraft:honeycomb` - Used for Honeycombs
-   `minecraft:minecart` - Used for all types of Minecarts
-   `minecraft:potion` - Used for Potions (note: only default Potions, not Splash or Lingering)
-   `minecraft:shears` - Used for Shears
-   `minecraft:shulker_box` - Used for all Shulker Boxes
-   `minecraft:spawn_egg` - Used for all Spawn Eggs
-   `minecraft:thrown_potion` - Used for Splash Potions and Lingering Potions
-   `minecraft:tnt` - Used for TNT Blocks
-   `minecraft:wind_charge` - Used for Wind Charges
-   `minecraft:wither_skeleton_skull` - Used for Wither Skeleton Skulls

### Dispense Behavior Types

**`minecraft:brush_armadillo`**

-   Brushes an Armadillo in front of the Dispenser
-   No additional fields

**`minecraft:charge_respawn_anchor`**

-   Charges a Respawn Anchor in front of the Dispenser
-   If the Respawn Anchor is already fully charged, no further behaviors are tried
-   No additional fields

**`minecraft:convert_to_mud`**

-   Converts the block in front of the Dispenser to Mud in case it has the `#minecraft:convertible_to_mud` block tag.
-   The item needs to contain a Water potion, otherwise it fails
-   No additional fields

**`minecraft:drop_item`**

-   The item is dropped as an item entity
-   No additional fields

**`minecraft:empty_bucket`**

-   Empties the bucket in front of the Dispenser
-   The item needs to be a bucket, otherwise it fails
-   No additional fields

**`minecraft:equip`**

-   Equips the item onto a living entity in front of the Dispenser
-   The item must be equippable onto a slot of the entity
-   No additional fields

**`minecraft:equip_chest`**

-   Equips a Chest onto a tamed mob that can carry a Chest in front of the Dispenser
-   No additional fields

**`minecraft:equip_sulfur_cube`**

-   Gives the item to a Sulfur Cube in front of the Dispenser
-   The item needs to be in the `#minecraft:sulfur_cube_swallowable` item tag, otherwise it fails
-   No additional fields

**`minecraft:fill_bottle`**

-   Fills the bottle from the block in front
-   No additional fields

**`minecraft:fill_bucket`**

-   Picks up a fluid in front of the Dispenser, filling the bucket
-   No additional fields

**`minecraft:grow_plant`**

-   Grows a plant in front of the Dispenser
-   No additional fields

**`minecraft:ignite`**

-   Ignites the block in front of the Dispenser
-   No additional fields

**`minecraft:insert_into_container`**

-   Inserts the item into a container in front of the Dispenser
-   No additional fields

**`minecraft:place_armor_stand`**

-   Places an Armor Stand in front of the Dispenser
-   No additional fields

**`minecraft:place_block`**

-   Places the item as a block in front of the Dispenser
-   The item needs to be a block item, otherwise it fails
-   No additional fields

**`minecraft:place_boat`**

-   Places a Boat on water in front of the Dispenser
-   The entity type is determined by the `minecraft:entity_data` component of the item, and needs to be a Boat, Chest Boat, Raft or Chest Raft
    -   For any other entity type, the action fails
-   No additional fields

**`minecraft:place_minecart`**

-   Places a Minecart on rails in front of the Dispenser
-   The entity type is determined by the `minecraft:entity_data` component of the item, and needs to be a Minecart
    -   For any other entity type, the action fails
-   No additional fields

**`minecraft:shear`**

-   Shears a mob or harvests a beehive in front of the Dispenser
-   No additional fields

**`minecraft:shoot_projectile`**

-   Shoots the item as a projectile
-   The item needs to be a projectile item, such as an Arrow or Snowball
-   Additional fields:
    -   `offset` - vector of 3 doubles, the offset of the spawn position of the projectile from the center of the Dispenser
    -   `scale` - double, how far from the offset position to spawn the projectile, along the direction of the Dispenser
    -   `uncertainty` - non-negative float, the inaccuracy of the shot
    -   `power` - non-negative float, the velocity of the shot
    -   `sound` - optional object, the sound to play when shooting (defaults to `minecraft:block.dispenser.launch` with volume `1.0` and pitch `1.2`)
        -   `sound` - Sound Event to play
        -   `volume` - float provider, the volume of the sound
        -   `pitch` - float provider, the pitch of the sound

**`minecraft:spawn_golem_from_carved_pumpkin`**

-   Completes a Golem in front of the Dispenser
-   No additional fields

**`minecraft:spawn_mob`**

-   Spawns the entity defined by the `minecraft:entity_data` component in front of the Dispenser
-   No additional fields

**`minecraft:spawn_tnt`**

-   Spawns Primed TNT in front of the Dispenser
-   No additional fields

**`minecraft:transform_block`**

-   Transforms the block in front of the Dispenser using a Block Transformer
-   Additional field:
    -   `transformer` - Namespaced ID of the Block Transformer to use

**`minecraft:spawn_wither_from_wither_skeleton_skull`**

-   Completes a Wither in front of the Dispenser
-   No additional fields

### Data Components

**Added `minecraft:dispense_behavior`**

Determines what happens when the item is dispensed from a Dispenser.

-   Format: Namespaced ID of a `dispense_behavior` registry entry or an inline list of Dispense Behaviors

**`minecraft:entity_data`**

-   Boat and Minecart items now have this component by default, determining which entity is placed when the item is used or dispensed
    -   Entity types that do not match the type requirement result in the action failing

### Block Transformers

-   Added block transformer `minecraft:honeycomb`
    -   Used to wax blocks (currently only from dispensers)

### Particles

**Changed `minecraft:current_down`**

-   Added new field `radius` - float, the radius around the position to spawn the particle at

**Changed `minecraft:bubble_column_up`**

-   Added optional field `pop_chance` - float between 0.0 and 1.0, the chance that the particle will spawn a pop particle and play a pop sound once at the end of its lifecycle
    -   If omitted, defaults to `0.0`

### Dialogs

-   The game will now show red text and a warning tooltip if the user appears to be entering an email address into a dialog input field

## Resource Pack Versions 98.0 through 104.0

-   Certain language keys can no longer be replaced by resource packs:
    -   All keys beginning with `menu.custom_options`
    -   All keys beginning with `menu.custom_screen_info`

### UI Sprites

-   Added new UI textures:
    -   `recipe_book/slot_highlight_back.png`
    -   `recipe_book/slot_highlight_front.png`

### Shaders & Post-process Effects

-   `core/terrain.fsh` was modified to support the separate "Improved Fog" video setting

## Fixed bugs in 26.4 Snapshot 9

-   [MC-11739](https://bugs.mojang.com/browse/MC-11739) - Moving the scroll bar in the Creative mode inventory with the left mouse button and releasing it over the "Survival Inventory" tab switches to that tab
-   [MC-93384](https://bugs.mojang.com/browse/MC-93384) - Bubbles appear at the feet of drowning mobs
-   [MC-126913](https://bugs.mojang.com/browse/MC-126913) - Misleading error message when using local coordinates where they are not allowed
-   [MC-132067](https://bugs.mojang.com/browse/MC-132067) - Bubble popping sounds and particles aren't produced at the top of bubble columns
-   [MC-146740](https://bugs.mojang.com/browse/MC-146740) - Magma bubble column particles are misaligned
-   [MC-150635](https://bugs.mojang.com/browse/MC-150635) - `EntityCatSplitFix` does not properly retain the newly set `Trusting` tag during datafixing
-   [MC-152331](https://bugs.mojang.com/browse/MC-152331) - The barrier icon in the Spectator mode hotbar widgets does not use the updated texture
-   [MC-172634](https://bugs.mojang.com/browse/MC-172634) - Argument types contain syntactically incorrect examples
-   [MC-179165](https://bugs.mojang.com/browse/MC-179165) - Releasing the left mouse button over tabs in the Creative mode inventory clicks them even if the click started elsewhere
-   [MC-182892](https://bugs.mojang.com/browse/MC-182892) - The clocks and compasses within the Creative mode inventory are functional
-   [MC-183680](https://bugs.mojang.com/browse/MC-183680) - Recipe book buttons are not keyboard-navigable
-   [MC-191033](https://bugs.mojang.com/browse/MC-191033) - The textures of the Spectator mode hotbar widgets used for teleportation do not use the updated texture of eyes of ender
-   [MC-196142](https://bugs.mojang.com/browse/MC-196142) - Basalt delta particles always move northwest, unlike in Bedrock Edition
-   [MC-227327](https://bugs.mojang.com/browse/MC-227327) - Dragon fireballs can collide with the ender dragon itself, resulting in floating area effect clouds
-   [MC-233818](https://bugs.mojang.com/browse/MC-233818) - Recipe book previews do not display their tooltips when hovered over while the recipe book is closed
-   [MC-233889](https://bugs.mojang.com/browse/MC-233889) - Hovering over tabs in the recipe book doesn't display any tooltips
-   [MC-240966](https://bugs.mojang.com/browse/MC-240966) - Lava particles don't glow, unlike dripping obsidian tear particles
-   [MC-247234](https://bugs.mojang.com/browse/MC-247234) - Splash and bubble particles produced when coming into contact with flowing water are displayed slightly too high
-   [MC-254668](https://bugs.mojang.com/browse/MC-254668) - Pressing Escape on the death screen's title screen warning respawns the player
-   [MC-261386](https://bugs.mojang.com/browse/MC-261386) - Tabs in the Creative mode inventory inconsistently react to the mouse being released
-   [MC-270414](https://bugs.mojang.com/browse/MC-270414) - Growing area effect clouds that collide with water create bubble and splash particles
-   [MC-276133](https://bugs.mojang.com/browse/MC-276133) - Cannot close the inventory after clicking a recipe in the recipe book with the "Open/Close Inventory" key bind bound to Enter
-   [MC-304749](https://bugs.mojang.com/browse/MC-304749) - The mouse cursor doesn't change to the pointing hand shape when hovering over recipes in the recipe book
-   [MC-310401](https://bugs.mojang.com/browse/MC-310401) - Phantoms can attack through corners
-   [MC-312243](https://bugs.mojang.com/browse/MC-312243) - Some strings are missing an article before an adjective that follows a verb, unlike similar strings
-   [MC-312250](https://bugs.mojang.com/browse/MC-312250) - Some lead closed caption strings aren't in the correct tense, unlike similar strings
-   [MC-312252](https://bugs.mojang.com/browse/MC-312252) - Some error strings introduce the invalid value with a colon instead of surrounding it with single quotes, unlike similar strings
-   [MC-312255](https://bugs.mojang.com/browse/MC-312255) - Some chunk generation labels on the debug overlay are abbreviated, unlike similar labels
-   [MC-312258](https://bugs.mojang.com/browse/MC-312258) - Some descriptive tooltip and error message strings lack a period, unlike similar strings
-   [MC-312260](https://bugs.mojang.com/browse/MC-312260) - Some friends list narration strings are missing articles and possessive determiners
-   [MC-312291](https://bugs.mojang.com/browse/MC-312291) - Some jigsaw block tooltip strings are improperly capitalized, unlike similar strings
-   [MC-312299](https://bugs.mojang.com/browse/MC-312299) - The `subtitles.entity.generic.death` string is formatted inconsistently
-   [MC-312365](https://bugs.mojang.com/browse/MC-312365) - Worlds' icons in the world selection screen briefly show the missing texture when returning from another screen
-   [MC-312649](https://bugs.mojang.com/browse/MC-312649) - Ice crystals don't use the `strict_cutout` mipmap strategy, unlike amethyst clusters
-   [MC-312673](https://bugs.mojang.com/browse/MC-312673) - The narrator reads the recipe book button and tabs as "button" without providing any context
-   [MC-312753](https://bugs.mojang.com/browse/MC-312753) - `/item` uses the wrong evaluation order for `filtered` and `limit_slots` slot sources
-   [MC-312766](https://bugs.mojang.com/browse/MC-312766) - Fire still does not make its extinguishing sound when water flows into it
-   [MC-312826](https://bugs.mojang.com/browse/MC-312826) - `/kill` fails to kill the target if it recently survived 3.4028235E38+ damage due to the Resistance effect
-   [MC-312903](https://bugs.mojang.com/browse/MC-312903) - `/item` selects fewer slots than expected with nested `limit_slots` slot sources inside a `group` slot source
-   [MC-312940](https://bugs.mojang.com/browse/MC-312940) - The sounds of fire charges being shot from dispensers are controlled by the "Hostile Mobs" sound category instead of "Blocks"
-   [MC-312941](https://bugs.mojang.com/browse/MC-312941) - The sounds of fireworks being shot from dispensers are controlled by the "Friendly Mobs" sound category instead of "Blocks"
-   [MC-312967](https://bugs.mojang.com/browse/MC-312967) - Implicit empty-slot filtering in `/item modify` makes slot selection differ from all other commands
-   [MC-313021](https://bugs.mojang.com/browse/MC-313021) - `/item override` leaves destination slots unchanged when the source selects no slots
-   [MC-313067](https://bugs.mojang.com/browse/MC-313067) - Snowballs can now apply knockback to players while they're blocking
-   [MC-313082](https://bugs.mojang.com/browse/MC-313082) - Debug messages for toggling chunk boundaries and entity hitboxes are displayed in chat when the "Reduced Debug Info" option is enabled
-   [MC-313083](https://bugs.mojang.com/browse/MC-313083) - The debug shortcut for copying your location still functions when the "Reduced Debug Info" option is enabled
-   [MC-313086](https://bugs.mojang.com/browse/MC-313086) - The player inventory model no longer looks at the cursor correctly when the player's `scale` attribute is modified
-   [MC-313090](https://bugs.mojang.com/browse/MC-313090) - Pressing Space or Enter no longer refills items in the trading UI
-   [MC-313109](https://bugs.mojang.com/browse/MC-313109) - `/rotate` no longer properly rotates mobs
-   [MC-313126](https://bugs.mojang.com/browse/MC-313126) - The oversized chunk warning produced by `RegionFile` contains a mismatched brace
-   [MC-313141](https://bugs.mojang.com/browse/MC-313141) - The speed boost from using a carrot on a stick on a pig or a warped fungus on a stick on a strider is not saved to NBT
-   [MC-313144](https://bugs.mojang.com/browse/MC-313144) - `upgradeWorld.progress.type.regions` displays as a raw translation key
-   [MC-313163](https://bugs.mojang.com/browse/MC-313163) - Ice balls can damage a perched ender dragon, unlike similar projectiles
-   [MC-313175](https://bugs.mojang.com/browse/MC-313175) - Arguments after `/execute positioned over` can no longer be parsed
-   [MC-313181](https://bugs.mojang.com/browse/MC-313181) - The string type of string arguments is serialized to a field called `type`, conflicting with the argument type itself in the data generator report
-   [MC-313186](https://bugs.mojang.com/browse/MC-313186) - Water bottles stacked higher than 1 give back 2 glass bottles per 1 use when converting dirt to mud
-   [MC-313188](https://bugs.mojang.com/browse/MC-313188) - `/schedule` can schedule functions for negative times now
-   [MC-313189](https://bugs.mojang.com/browse/MC-313189) - `/say` and `/msg` produce unsigned system messages now
-   [MC-313196](https://bugs.mojang.com/browse/MC-313196) - Lava and powder snow fog no longer render when the camera is just above the surface
-   [MC-313197](https://bugs.mojang.com/browse/MC-313197) - Unknown ID errors in commands show a raw "ResourceKey;;[;;...;;];;"
-   [MC-313207](https://bugs.mojang.com/browse/MC-313207) - Invalid text components and styles in commands show an internal "exceptionType is null" error
-   [MC-313210](https://bugs.mojang.com/browse/MC-313210) - The game crashes when a resource pack fails to load
-   [MC-313212](https://bugs.mojang.com/browse/MC-313212) - `/execute (if|unless) (blocks|data)` commands no longer redirect back to `execute`
-   [MC-313246](https://bugs.mojang.com/browse/MC-313246) - The `chunk_source_stats` debug overlay entry can no longer be used

---

