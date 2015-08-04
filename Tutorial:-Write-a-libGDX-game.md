This is intended to replace the [Gosu tutorial](https://github.com/ruboto/ruboto/wiki/Tutorial%3A-write-a-gosu-game), since `gosu-android` is no longer maintained. You should have Ruboto already set up and have an idea of how to work with it.  You also probably should have some experience working with libGDX.

This is pretty easy:

- Clone the [libGDX-Ruboto repository](https://github.com/ashes999/libgdx-ruboto). This is a template repository which contains a dummy libGDX game, configured to run on Ruboto.
- Run `rake debug`.
- Deploy and test `bin/libgdx.apk` on your Android VM or device.

The core game code lives in `src/main_game.rb`. Feel free to restructure it to create your game however you want.

Note that this uses JARs from libGDX 1.6.1 (the last release available in a zip file). If you want to upgrade, you need to scrounge Maven for the requisite JARs.