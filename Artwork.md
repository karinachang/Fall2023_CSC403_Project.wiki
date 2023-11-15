The game features a images which are displayed in the program using a `PictureBox` object. Images are manipulated in the designer files of `FrmLevel.cs` and `FrmBattle.cs` and are stored within `Properties/Resources.resx`. All images were created using both Microsoft Paint and Paint 3D.

# Enemies
## Reese's
There are seven variations of the image `enemy_reeses.fw.png`. Their naming scheme is `enemy_reeses#.png` where the `#` is replaced with their respective number. These enemies are haunting level one and are made to seem like they are floating. Each variation of Reese's has a unique companion animal.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses.fw.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses1.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses2.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses3.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses4.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses5.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses6.png' width="200">

The images are named `enemy_kitkat.fw.png`, `enemy_reeses.fw.png`, and `enemy_hersheys.png`. The names follow the naming scheme from the given code base, where normal enemies have the extension `.fw.png`. An object of class `Enemy` has an image method which sets the image displayed to a chosen background image. 

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat.fw.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_hersheys.png' width="200">


***

After an enemy is engaged in battle, their image is set to `enemy_dead.png`.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_dead.png' width="175">

# Walls

All walls use the same image, `wall.jpg`. The walls are made to mimic a pumpkin pail that a child would use to trick-or-treat. 
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/wall.jpg'>