# Overview

This page documents the Pause feature in the FrmLevel class. This feature allows players to pause the game, altering the background, and displaying specific buttons and messages.
Purpose:

To give players a way to halt the game, which provides an opportunity to strategize, take a break, or exit.
Parameters:

    isPaused: Boolean flag indicating whether the game is paused.
    pauseBegin: DateTime to record when the pause started.
    totalTimePaused: TimeSpan to keep track of how long the game has been paused.

# Output:

None, but the game state changes to "Paused" or "Unpaused".

# Actions:

    Toggles the isPaused flag when "Escape" key is pressed.
    Records the time when pausing starts and stops.
    Changes background to a blur and possibly alters its color.
    Adds "Exit" and "Restart" buttons with altered colors when paused.
    Removes all pause-related UI elements when unpaused.
    Prevents in-game actions like character movement and game state updates when paused.

C# Code:

    Toggle the pause state: isPaused = !isPaused;

    Record when pausing starts and stops:

    csharp

pauseBegin = DateTime.Now;
totalTimePaused += DateTime.Now - pauseBegin;

Add or Remove Pause UI elements:

csharp

BlurBackground();
AddPauseButtons();
Controls.RemoveByKey("blurOverlay");

Skip game updates if paused:

csharp

    if (isPaused) {
        return;
    }

How to Use:

Simply press the "Escape" key to pause or unpause the game.
Example Use Cases:

    Plan Your Next Move: Pause the game to think about your strategy.
    Take a Breather: Use the pause function to take a short break.
Advanced Features:
Background Alteration

When the game is paused, the background gets a blur effect to focus attention on the pause menu.
C# Code:

csharp

private void BlurBackground() {
    // ... [Code to blur background]
}

Here, the BlurBackground() method handles applying the blur to the game's background. It could use image processing or graphic overlay techniques to achieve the blur effect.
Button Styling

During a pause, "Exit" and "Restart" buttons appear on the screen with specific styles.
C# Code:

csharp

private void AddPauseButtons() {
    // Create Exit button
    Button btnExit = new Button();
    btnExit.Name = "btnExit";
    btnExit.Text = "Exit";
    // Add custom styling here for Exit button
    // ...

    // Create Restart button
    Button btnRestart = new Button();
    btnRestart.Name = "btnRestart";
    btnRestart.Text = "Restart";
    // Add custom styling here for Restart button
    // ...

    // Add buttons to form controls
    this.Controls.Add(btnExit);
    this.Controls.Add(btnRestart);
}

In the AddPauseButtons() method, two buttons ("Exit" and "Restart") are created. Custom styling can be applied to each button by altering their properties, such as BackColor, ForeColor, Font, etc., after their creation but before they're added to this.Controls.
Color Changes

The background color and button colors could change when pausing. This would also be managed in the BlurBackground() and AddPauseButtons() methods.
C# Code Example for Changing Color:

csharp

// In BlurBackground()
this.BackColor = Color.FromArgb(128, 0, 0, 0); // Semi-transparent dark color

// In AddPauseButtons()
btnExit.BackColor = Color.Red;
btnRestart.BackColor = Color.Green;

Here, the background gets a semi-transparent dark color when the game is paused. The "Exit" button turns red, and the "Restart" button turns green.

Future Improvements:

    Add a countdown when resuming from pause.
    Display the total time paused on the UI.
    More customizable styles and themes for the pause menu.