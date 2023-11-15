# Overview
For each level the player is on, there is a different enemy they must fight. These enemies are made up of different classes with different health values. Each class of enemy also deals a variety of damage. In order to deal damage to an enemy, the player must beat the enemy in rock, paper, scissors. After an enemy is defeated, the player regains health.

# Enemy Classes
The three different enemy classes are `Reeses.cs`, `KitKat.cs`, and `BossHershey.cs`. Reeses' max health is 10, KitKat's max health is 14, and BossHershey's max health is 30.

# Rock, Paper, Scissors
In each battle instance (`FrmBattle_Reeses.cs`, `FrmBattle_KitKat.cs`), the player can choose rock, paper, or scissors. Once the player chooses, a random number between 0 and 2 is chosen as the enemies choice of rock, paper, or scissors in `EnemyChoice` function. This enemy choice is displayed in the middle of the screen using `lblEnemyChoice` The result of the matchup between player's choice and enemy's choice is determined in the `Player_v_Enemy` function. If the player's choice beats the enemies, the player's hit deals damage based on the `PlayerHitAmount` function. If the player's choice loses to the enemies', then the enemy deals damage based on the `EnemyHitAmount` function. If it is a tie, no damage is dealt.


# Boss Battle
During the boss battle, the enemy is coded to always play scissors. If the player hits BossHershey with rock, the boss immediately dies. Should the player choose scissors, they will lost half of their health. If the player chooses paper, they will lose the battle.
