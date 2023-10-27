# Intro

Solution execution begins in `Program.cs` From here, the file `Menu.cs` is run so the user first sees the menu upon running.
The menu features a title label, an image, and 2 buttons to start the game and edit settings. The theme song also starts playing from within `Menu.cs` For more on that, go here: [Audio](https://github.com/karinachang/Fall2023_CSC403_Project/wiki/Audio)

<img src="https://github.com/karinachang/Fall2023_CSC403_Project/assets/80844614/75db0d52-c48a-429f-a7e9-8d010f32d47a" width="600">

# Start Game

Selecting the Start Game button hides the `Menu.cs` window but leaves it running in the background to allow the theme song to continue playing. The file `FrmLevel.cs` is then opened which is the actual gameplay of the program. The `FrmLevel.cs` instance is run with a `ShowDialog()` method which means execution control will return to `Menu.cs` once `FrmLevel.cs` is closed.


