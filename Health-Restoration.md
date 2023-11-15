# Overview
There are three functions that restore a player's health: `RestoreHealth`, `AddFive` and `AddSeven`. When the player defeats an enemy, they will regain some health. After completing a level, the player's health will be fully restored.

# RestoreHealth
This function fully restores the player's health. It is called each time the player completes a level.

# AddFive
In `FrmBattle_Reeses.cs`, the function `AddFive' adds five to the player's health. If adding five health exceeds the players max health, the player's health is returned to full. It is called after defeating a Reeses enemy.

# AddSeven
In `FrmBattle_KitKat.cs`, the function `AddSeven` adds seven to the player's health. If adding the health causes the player's health to go over their max health, the health is returned to full. It is called after defeating a KitKat enemy.
