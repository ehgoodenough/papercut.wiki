Enemies each have an overall behavior script that calls movement and/or attack scripts based on various criteria (primarily distance to player).  Each of these needs to be given a boolean value (stored in the monster data and fed to the behavior function) to determine whether or not they can move AND attack.  Each script has criteria for calling attack, but if the boolean value is true then they’ll call a movement script before calling their attack script (and they’ll base their attack evaluation based on what their location will be after moving).

**Overall Behaviors:**

* Random strikes

    * Has a X in Y chance of attacking on each beat.

* Strike when near

    * If the player is within X tiles, attack.

* Strike when player within direct orthogonal line (Luxury Feature)

    * If the player’s tx or ty value is the same as the monster, then attack.

* Strike every X turns (Luxury Feature)

    * The monster has a countdown timer that begins at X and decrements each beat.  If the monster’s countdown timer reaches zero, then attack and reset the monster’s countdown timer to X.

***

**Movement Behaviors:**


**Basic Movement:**

* Random

    * Pick a completely random direction (of 8).

* Random Toward

    * Pick randomly from the three tiles closest to the player’s direction.

* Toward (Luxury Feature)

    * Find the closest adjacent tile to the player’s direction and step there.

* Random Away (Luxury Feature)

    * Pick randomly from the three tiles furthest from the player’s direction.

* Maintain Orthogonal (Luxury Feature)

    * Find the axis on which the monster is closer to the player and take a step towards the player along that orthogonal axis.

* Sidestep (Luxury Feature)

    * Take a modified Random Towards step, eliminating any tiles containing or adjacent to other monsters from the random selection (this may result in no step being taken).

**Advanced Movement:**

* Repetition (Luxury Feature)

    * Repeat [basic movement type] X times.

* Boo (Luxury Feature)

    * If the player is facing toward (attacking towards or, if not attacking, moving towards) the monster, then do not move.  Otherwise, [call basic movement type]

* Charge (Luxury Feature)

    * If the player is within X tiles, make a linear move directly onto the player’s tile.  Otherwise, [call basic movement type].


* Range-Dependent (Luxury Feature **Low Priority**)

    * If the distance to the player is less than X tiles, [call basic movement type].  Otherwise, [call other basic movement type].
***


**Attack Behaviors:**

* Long

    * Strike two tiles in an orthogonal direction.

* Wide

    * Strike three adjacent tiles in a line, centered on the target direction.

* Narrow

    * Strike one tile in the closest orthogonal direction to the target and one tile in the closest diagonal direction.

* Omnidirectional (Luxury)

    * Strike all adjacent tiles.

* Delayed AoE (Luxury)

    * Designate mark a random tile adjacent to the target (with a bomb or spell graphic?), then next beat strike that tile and all adjacent tiles.

* Projectile (Luxury)

    * Spawn a projectile traveling in the direction of the target.