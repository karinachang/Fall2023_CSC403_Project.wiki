# Overview
Resets the player's health.

# Purpose
After defeating an enemy, take the player's current health and determine how much was lost during the battle. Restore that amount to the player's health.

# C# Code
```       
int currentHealth = player.Health;
int healthToAdd = 20 - currentHealth;
player.AlterHealth(healthToAdd);
```
