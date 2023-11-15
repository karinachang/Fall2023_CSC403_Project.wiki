# Playback

The game features four songs, one for the menu and each level. All song files are `.wav` files stored in `Resources.resx` as well as in the `data` folder. Audio is played using the `SoundPlayer` Class from the imported `System.Media` Namespace. Files are loaded into the `SoundPlayer` object by calling `Properties.Resources.filename`. The `PlayLooping()` method is utilized to begin song playback. Songs are ended by playing another song.

# Menu

Start Playback: `Menu.cs` | End Playback: `BackStory.cs` | Audio File: `menu.wav` | Created With: Live Instruments

# Level 01 - Reese's Roost

Start Playback: `CutScene.cs` | End Playback: `FrmLevel.cs` | Audio File: `slowdramatic.wav` | Created With: FL Studio

# Level 02 - Kit Cat Cove

Start Playback: `CutScene2.cs` | End Playback: `FrmLevel2.cs` | Audio File: `wahwahwah.wav` | Created With: FL Studio

# Level 03 - Hershey's Hideaway

Start Playback: `CutScene3.cs` | End Playback: `FrmLevel3.cs` | Audio File: `boss.wav` | Created With: Live Instruments

# Mute/Unmute -

The game's mute function and has a global music control called `GlobalMuteState()`. It tracks each of the files audio output and checks if the mute/unmute state matches the previous files mute/unmute state. The mute/unmute button can be accessed and changed by both the start menu as well as any of the levels pause function.
