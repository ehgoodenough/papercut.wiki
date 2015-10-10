Each enemy in this list will have a overall behavior type, which will call other specific behaviors.  These behaviors can be found on the [Enemy Behaviors page](https://github.com/ehgoodenough/papercut/wiki/Enemy-Behaviors).

* Flailing Zombie

    * Cannot attack while moving.

    * Overall Behavior: Random strikes (1 in 3 chance to attack).

    * Attack Type: Narrow.

    * Move Type: Random Toward.

    * Specials: None.

* Shield Skeleton (Luxury Feature)

    * **Can** attack while moving.

    * Overall Behavior: Strike when near (within one tile of player)

    * Attack Type: Wide.

    * Move Type: Charge if within 6 tiles, Random Toward otherwise.

    * Specials: cannot be damaged from the front (as defined by the direction the monster is moving or attacking).  Requires three hits to kill.

* Spear Thing(?) (Luxury Feature)

    * **Can** attack while moving.

    * Overall Behavior: Strike when player within direct orthogonal line.

    * Attack Type: Long.

    * Move Type: Maintain Orthogonal.

    * Specials: None.

* Sorcerer Thing(?) (Luxury Feature)

    * Cannot attack while moving.

    * Overall Behavior: Strike every 3 turns.

    * Attack Type: Delayed AoE

    * Move Type: Random Away.

    * Specials: None.

* Assassin Thing(?) (Luxury Feature)

    * **Can** attack while moving.

    * Overall Behavior: Strike when near (within 1 tile of player).

    * Attack Type: Narrow.

    * Move Type: Boo, otherwise (if player facing away) Repeat Toward 3 times.

    * Specials: None.

* Dervish Thing(?) (Luxury Feature)

    * **Can** attack while moving.

    * Overall Behavior: Random Strikes (1 in 2 chance to attack)

    * Attack Type: Omnidirectional.

    * Move Type: Random.

    * Specials: Spawns a Delayed AoE attack when killed.

* Archer Thing(?) (Luxury Feature)

    * Cannot attack while moving.

    * Overall Behavior: Strike every 4 turns.

    * Attack Type: Projectile.

    * Move Type: Range-Dependent; if player within 12 tiles, Random Away.  Else, Random Sidestep.

    * Specials: None.