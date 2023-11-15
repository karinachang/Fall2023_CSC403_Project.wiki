The game incorporates a dynamic health bar to visually represent the player's health status. This feature enhances the player's in-game experience by providing immediate visual feedback on their health status. The health bar system is implemented using C# and the .NET Windows Forms framework.

## Implementation Details

>     Location: FrmLevel.cs
>     Primary Classes and Controls: PictureBox, Label
>     Functionality: Displays and updates the player's health in real time.

## Features

>     Health Bar Initialization:
>         The health bar system is initialized through the InitializeHealthBar() method.
>         It creates two PictureBox objects: healthBarBackground (gray background) and healthBar (green foreground), representing the health bar's maximum and current values, respectively.
>         A Label (lblHealthValue) is used to display the numeric health value next to the health bar.

>     Location and Size:
>         Positioned at the bottom left corner of the game window.
>         The health bar size is set to 200x25 pixels, ensuring visibility and readability.

>     Color Coding:
>         The health bar uses color coding to represent health status: Green for the health value and Gray for the background.

>     Updating Health Bar:
>         The UpdateHealthBar() method dynamically adjusts the width of healthBar based on the player's current health percentage.
>         The current health value is also updated in lblHealthValue.

>     Integration with Game Mechanics:
>         The health bar updates in real time, reflecting changes in the player's health due to in-game events such as battles.
>         Health bar updates are triggered following battles and other events affecting the player's health.

## Usage

>     Initialization: Called within the FrmLevel_Load method to set up the health bar upon level load.
>     Updating: The UpdateHealthBar() method is called whenever there's a change in the player's health, such as after a battle in the Fight() method.

## Design Considerations

>      Visibility: The health bar's placement and color scheme are chosen for optimal visibility against various game backgrounds.
>      Flexibility: The system is designed to accommodate changes in the player's maximum health, allowing for scalability in game design.
>      User Experience: The addition of a health bar provides a user-friendly way to keep track of health status, enhancing the overall gameplay experience.

## Dependencies

>     System.Drawing: For rendering the health bar and label.
>     Player Class: Relies on the Health property of the Player class for current health values.