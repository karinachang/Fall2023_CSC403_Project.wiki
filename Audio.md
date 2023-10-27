The game features a theme song which is run in the program using a `SoundPlayer` object.

# Theme

The theme song was created using FL Studio. It is called `theme.wav` and is stored within `Properties/Resources.resx`
Song playback begins within [`Menu.cs`](https://github.com/karinachang/Fall2023_CSC403_Project/wiki/Menu) since this is the first page the user sees on execution.
This is achieved by creating a `SoundPlayer` instance for the file which is retrieved using `Properties.Resources.theme`
Song playback automatically ends when the program is closed in any way.

# SoundPlayer

Audio is played using the `SoundPlayer` Class from the imported `System.Media` Namespace.
Only the `PlayLooping()` method is utilized within the solution.