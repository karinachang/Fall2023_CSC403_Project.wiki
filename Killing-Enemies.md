The apparent death of enemies is handled in two separate ways between the level screen and battle screen. 

# Level Screen
An enemy will always lose a battle against the player. Because of this, when an enemy is engaged in battle, they will be considered dead in `FrmLevel.cs`. This is achieved by collision handling. When a player collides with an enemy with health above zero, the enemy displayed image switches to `dead_enemy.png` that is stored in `/Properties/resources.rsx`. 

# Battle Screen
After an enemy has health below 0 in battle, a death message is displayed and a prompt to close the battle window appears. More functionality can be read about in [`Win Loss messages`](https://github.com/karinachang/Fall2023_CSC403_Project/wiki/Win-Loss-messages).




