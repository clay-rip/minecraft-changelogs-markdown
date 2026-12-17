# Minecraft 26.4.1 Release Candidate 4

We're not quite done yet! Today we're shipping release candidate 4 for 26.4.1. If no further critical issues are found, this will be the version we ship for the full hotfix release.

Happy mining!

Changes

-   Fixed an issue where resetting a realms world didn’t work correctly

---

# Minecraft 26.4.1 Release Candidate 3

Another day, another release candidate! Today we're shipping the third release candidate for 26.4.1, addressing one more bug found after the release of Deep Freeze. If no further critical issues are found, this will be the version we ship for the full hotfix release.

Happy mining!

## Fixed bugs in 26.4.1 Release Candidate 3

-   [MC-313903](https://bugs.mojang.com/browse/MC-313903) - Sprinting on soul soil next to a wall while wearing boots enchanted with Soul Speed with a high enough FOV displays the suffocation overlay

---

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

