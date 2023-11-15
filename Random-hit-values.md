# Overview
Players and enemies deal random damage when attacking. Two functions playerHitAmount and enemyHitAmount were created to determine how much damage the opponent will take. Depending on the enemy class, enemyHitAmount will have a lower probability of hitting their lowest amount.

# PlayerHitAmount
The a random integer from 0 to 2 is chosen to determine if the function will return -3, -4, or -5. When the player hits, this number is multiplied by 2 due to their strength multiplier, making the true range of the player's attack is -6, -8, and -10.

# EnemyHitAmount
Depending on the level a player is in, enemies will have different values they can hit. 
## Level 1
When a player loses a rock, paper, scissors match against Reeses enemy, a random integer from 0 to 3 determines if the function will return -3, -4, -5, or -6.
## Level 2
Once a player loses a rock, paper, scissors match against KitKat enemy, a random integer from 0 to 3 is chosen. The function can return -4, -5, or -6 hit values, with -5 being more common.