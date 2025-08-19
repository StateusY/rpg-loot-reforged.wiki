# Attack calculations
Currently the system iterates through every possible damage type and checks if the player has any value in any of the damage types then stores those. this may be a little laggy so there is a way to optimize it.

**Pre Compiled Damages**
Anytime the players damage attribute changes, we can store it in the per player storage. so instead of fetching all the possible damage on hit, we just assume the player is correctly keeping track of it. I do not know how mobs could do this. Depending on how the attributes are stored on the mob, it could be just as simple as just copying the data from there that we need.