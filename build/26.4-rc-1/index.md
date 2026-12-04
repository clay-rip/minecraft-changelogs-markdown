# Minecraft 26.4 Release Candidate 1

Today we're shipping the first release candidate for 26.4, the Deep Freeze game drop! We've fixed a few more bugs, and if no critical issues are found, this will be the version we ship for the full release.

Happy mining!

## Technical Changes

-   The Data Pack version is now 129.0

## Data Pack Version 129.0

### Dispense Behavior Types

#### Changed `minecraft:shoot_projectile`

The `uncertainty` and `power` float fields have been changed to only accept values between `0` and `128`

## Fixed bugs in 26.4 Release Candidate 1

-   [MC-313660](https://bugs.mojang.com/browse/MC-313660) - Breaking a straw bed now plays the `block.straw_bed.break_leave` sound event instead of `block.straw_bed.break`
-   [MC-313701](https://bugs.mojang.com/browse/MC-313701) - The server becomes unresponsive and eventually crashes when dispensers shoot projectiles with very high power