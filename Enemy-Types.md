Each enemy in this list will have a overall behavior type, which will call other specific behaviors.  These behaviors can be found on the [Enemy Behaviors page](https://github.com/ehgoodenough/papercut/wiki/Enemy-Behaviors).

* Flailing Zombie

    * Cannot attack while moving.

    * Overall Behavior: Strike randomly (1 in 3 chance to attack).

    * Attack Type: Narrow.

    * Move Type: Random Toward.

    * Specials: None.

* Shield Skeleton (Luxury Feature)

    * **Can** attack while moving.

    * Overall Behavior: Strike when near (within one tile of player)

    * Attack Type: Wide.

    * Move Type: Charge if within 6 tiles, Random Toward otherwise.

    * Specials: cannot be damaged from the front (as defined by the direction the monster is moving or attacking).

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