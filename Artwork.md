The game features a images which are displayed in the program using a `PictureBox` object. Images are manipulated in the designer files of `FrmLevel.cs` and `FrmBattle.cs` and are stored within `Properties/Resources.resx`. All images were created using both Microsoft Paint and Paint 3D.

# Enemies
An object of class `Enemy` has an image method which sets the image displayed to a chosen background image. This class was replaced per level with classes titled `Kitkat`, `Reeses`, and `BossHersheys`.

## Reese's
There are seven variations of the image `enemy_reeses.fw.png`. Their naming scheme is `enemy_reeses#.png` where the `#` is replaced with their respective number. These enemies are haunting level one and are made to seem like they are floating. Each variation of Reese's has a unique companion animal.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses.fw.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses1.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses2.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses3.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses4.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses5.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_reeses6.png' width="200">

## KitKat
There are ten variations of the image `enemy_kitkat.fw.png`. Their naming scheme is `enemy_kitkat#.png` where the `#` is replaced with their respective number. These enemies are in various Halloween costumes to fit the game's general theme.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat.fw.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat1.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat2.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat3.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat4.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat5.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat6.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat7.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat8.png' width="200">
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_kitkat9.png' width="200">

## Hershey's
This image is the final boss named `enemy_hersheys.png`. 
 
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_hersheys.png' width="200">


## Dead Enemies

After an enemy is engaged in battle, their image is set to `enemy_dead.png`.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/enemy_dead.png' width="175">

# Walls
Walls on levels one and two are transparent. `wall.jpg` is used in level three to create a maze and provide the feeling of a dungeon.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/wall.jpg'>

# Doors
A door is a passageway between levels that is only open when a clear condition is met. 

On level one, the closed door is `door.jpg`. Once the clear condition for the level is met, the door's image then switches to `door_open.jpg`.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/door.jpg'>
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/door_open.jpg'>

On level two, the closed door is `wall.jpg`. In this case, the image is used as a pile of rocks rather than as a wall. Once the clear condition for the level is met, the door's image then switches to `wall destroyed.png`. 

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/wall.jpg'>
<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/wall destroyed.png'>

# Backgrounds
There are unique background images for level one and two.

The background image of level one, `reesesroost.png`, mimics an old wooden hallway, similar to a haunted house.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/reesesroost.png'>

The background image of level two, `kitcatcove.png`, is a watery cove where KitKats live. This image was inspired by the Moon Pool from the show H2O: Just Add Water.

<image src='https://github.com/karinachang/Fall2023_CSC403_Project/blob/main/Project/Fall2020_CSC403_Project/data/kitcatcove.png'>
