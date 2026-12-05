# Fighting Game

An original Nintendo DS homebrew game intended for play in Delta on iOS.

## Project status

Repository initialized. Game code, assets, a build configuration, and a playable ROM have not been added yet.

## Development direction

- Target: Nintendo DS, producing a `.nds` ROM.
- Planned language: C or C++.
- Planned toolchain: [devkitPro](https://devkitpro.org/) with devkitARM and libnds. Start from a current official DS example to establish the build configuration.
- Use original or appropriately licensed artwork, music, and sound effects.

## Build and play workflow

Once a buildable project is added:

1. Build the game with the configured DS toolchain to produce a `.nds` file.
2. Transfer the `.nds` file to the Files app on your iPhone.
3. In Delta, use the plus button to import the game from Files.
4. Test controls, both screens, touch input, audio, and saving on the intended Delta version.

Delta compatibility must be verified with an actual build on iOS. Repository setup alone does not verify that the game runs.

## First development milestone

Create a small playable prototype with a title screen, two fighters, movement, one attack, health bars, and a round reset. Final controls, visual style, and game mechanics remain to be chosen.
