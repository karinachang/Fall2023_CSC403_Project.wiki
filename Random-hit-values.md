# Overview
Players and enemies deal random damage when attacking. Two functions playerHitAmount and enemyHitAmount were created to determine how much damage the opponent will take.

# Purpose
playerHitAmount will return an integer value of -2, -3, or -4.
enemyHitAmount will return an integer value of -3, -4, or -5.

# C# Code
The following code is for the player's hit amount.
```        
private int playerHitAmount()
        {
            Random rand = new Random();
            uint hit = (uint)rand.Next(0,3);

            if(hit == 0)
            {
                return -3;
            }
            if(hit == 1)
            {
                return -4;
            }
            if(hit == 2)
            {
                return -5;
            }
            else
            {
                return 0;
            }
        }
```

# When to use
The playerHitAmount function is called when the user attacks an enemy. If the enemy's health is greater than 0 after the player's attack, then enemyHitAmount is called for their attack.

Player damage:
`player.OnAttack(playerHitAmount())`

Enemy damage:
`enemy.OnAttack(enemyHitAmount())`

# Future Improvements
1. Certain enemies deal higher or lower amounts of damage depending on their class/level.
1. Player deals higher damage when holding a weapon.