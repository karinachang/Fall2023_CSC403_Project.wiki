# Structure

The application begins on a menu. Starting the game shows a game backstory that brings the player to the game levels. The game features three levels that are each preceded by a cutscene that shows the level title and an image. Each level gets progressively more difficult, and player health is fully restored at the start of each level. Each level also has its own song. The final boss also has a dialogue cut scene before battling. Each of these states is contained in a separate C# file listed in order of execution below. To transition from one file to the next requires the same general steps.
1. The user performs some action.
2. The current C# file is hidden with `this.Hide()`.
3. An instance of the next file is created and run with `instance.ShowDialog()`.

# Program.cs

Application execution begins in `Program.cs` From here, the file `Menu.cs` is automatically run so the user first sees the menu upon running.

# Menu.cs

The menu features a title label, an image, and 2 buttons to start the game and mute/unmute audio. Selecting the Start Game button runs `BackStory.cs`.

# BackStory.cs

This is a slide that displays text telling the backstory of the game. Pressing the Enter key opens `CutScene.cs`.

# CutScene.cs

This is a cut scene for Level 1 - Reese's Roost. This title is displayed as well as an image. Pressing Enter begins the level by opening `FrmLevel.cs`.

# FrmLevel.cs

This is Level 1 - Reese's Roost. The win condition is met by killing all of the invisible ghost Reese's cups to open the door. Once the door is unlocked, the player can collide with the door to enter level 2. `CutScene2.cs` is opened on collision.

# CutScene2.cs

This is a cut scene for Level 2 - Kit Cat Cove. This title is displayed as well as an image. Pressing Enter begins the level by opening `FrmLevel2.cs`.

# FrmLevel2.cs

This is Level 2 - Kit Cat Cove. The win condition is met by killing a kit cat that has been given the key to the door at random. The door will open when the key holder is dead. Once the door is unlocked, the player can collide with the door to enter level 3. `CutScene3.cs` is opened on collision.

# CutScene3.cs

This is a cut scene for Level 3 - Hershey's Hideaway. This title is displayed as well as an image. Pressing Enter begins the level by opening `FrmLevel3.cs`.

# FrmLevel3.cs

This is Level 3 - Hershey's Hideaway. The level and entire game is complete by killing the boss - King Hershey. When first appearing on the screen, King Hershey is not visible. After colliding with an image of a dead enemy, the boss will become visible and can be fought. When colliding to fight the boss, the player is first redirected to a dialogue cutscene before finally fighting the boss. This cutscene is `CutSceneBoss.cs`.

# CutSceneBoss.cs

This is a dialogue cut scene before fighting the boss, King Hershey. King Hershey and Mr. Peanut's images are displayed as well as bantering text dialogue between the two. Pressing Enter begins the fight by closing `CutSceneBoss.cs` and opening the final fight.



