# Playback

The game features four songs, one for the menu and each level. All song files are `.wav` files stored in `Resources.resx` as well as in the `data` folder. Audio is played using the `SoundPlayer` Class from the imported `System.Media` Namespace. Files are loaded into the `SoundPlayer` object by calling `Properties.Resources.filename`. The `PlayLooping()` method is utilized to begin song playback while the `Stop()` method is used to end song playback.

# Menu

Level File: `Menu.cs` | Audio File: `menu.wav` | Created With: Live Instruments

# Level 01 - Reese's Roost

Level File: `FrmLevel.cs` | Audio File: `slowdramatic.wav` | Created With: FL Studio

# Level 02 - Kit Cat Cove

Level File: `FrmLevel2.cs` | Audio File: `wahwahwah.wav` | Created With: FL Studio

# Level 03 - Hershey's Hideaway

Level File: `FrmLevel3.cs` | Audio File: `boss.wav` | Created With: Live Instruments