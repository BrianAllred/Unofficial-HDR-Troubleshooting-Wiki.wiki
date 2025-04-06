# Common Issues on Emulator

## Yuzu

### The game hitches / stutters badly for a while, then it's fine

#### Solution

Play the game more to build the shader cache. Only 1-4 player modes.

#### Explanation

Yuzu builds animation shaders while it plays the game. It has to do this because of all the differences in players' hardware configurations means it needs to account for different GPUs and drivers, and the easiest way to do this is to build the shaders when needed. The shaders are cached, though, so once they're built, they won't need to build again (for that specific animation + GPU + driver combo).

### The game doesn't load / Yuzu immediately crashes

#### Solutions

1. Make sure you have Ultimate updated to version 13.0.3
2. Make sure all of your non-HDR plugins are updated for 13.0.3
3. Make sure yuzu is using the correct GPU in graphics settings
    - You *may* need to deselect a your GPU, save, and the reselect it
    - Or switch to OpenGL, save, and then switch back to Vulkan
4. If it's still an issue, right click Smash -> remove -> remove all transferable pipeline caches

#### Explanations

1. HDR requires 13.0.3
2. 13.0.3 requires updated plugins
3. Sometimes yuzu gets confused about what GPU it's supposed to use, especially in multi-GPU systems or in cases when you copy a yuzu install/config to another machine
4. Sometimes when HDR updates or you install a new GPU driver, the old shader cache becomes corrupted

## Shared issues

### Moves and characters don't have any effects

See [here](https://github.com/BrianAllred/Unofficial-HDR-Troubleshooting-Wiki/wiki/Switch-%E2%80%90-Common-Issues#moves-and-characters-dont-have-any-effects).

### I get a mod conflict when launching the game

See [here](https://github.com/BrianAllred/Unofficial-HDR-Troubleshooting-Wiki/wiki/Switch-%E2%80%90-Common-Issues#moves-and-characters-dont-have-any-effects).

### I get a skyline panic with error: Result code 514

See [here](https://github.com/BrianAllred/Unofficial-HDR-Troubleshooting-Wiki/wiki/Switch-%E2%80%90-Common-Issues#i-get-a-skyline-panic-with-error-result-code-514).

If you have the launcher set up, then you can also perform a launcher reinstallation (TODO - create reinstallation and uninstallation page).

### My game crashes when I start a match

See [here](https://github.com/BrianAllred/Unofficial-HDR-Troubleshooting-Wiki/wiki/Switch-%E2%80%90-Common-Issues#my-game-crashes-when-i-start-a-match).

### My game behaves oddly, and I just updated HDR and/or added and/or removed non-HDR mods

See [here](https://github.com/BrianAllred/Unofficial-HDR-Troubleshooting-Wiki/wiki/Switch-%E2%80%90-Common-Issues#my-game-behaves-oddly-and-i-just-updated-hdr-andor-added-andor-removed-non-hdr-mods).