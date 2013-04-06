##  Goal

Write a small game using Gosu.


## Prerequisites

You should have completed the [[Getting started with Ruboto]] tutorial.

This tutorial has been tested with the following setups

| Platform  |  JDK   |Ruby |Ruboto    |Ruboto Core| Device  |API level|Tester|
|-----------|--------|-----|----------|-----------|----------|--------|----------|
|OS X 10.8.3|1.7.0_15|1.9.3|0.11.0.dev|   0.5.3   | Emulator |   10   |[donV](https://github.com/donV)|


## Further reading

http://www.libgosu.org


## Create the app and install it

Connect your device or start the emulator.

```
ruboto gen app --package org.ruboto.example.arkanoid
cd arkanoid
rake install start
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)


## Add the Arkanoid activity from the [gosu_android](https://github.com/neochuky/gosu-android) repository

Copy the contents of the Arkanoid example from the gosu_android examples directory:

https://github.com/neochuky/gosu-android/blob/master/examples/arkanoid.rb

The contents should replace the content of the **src/arkanoid_activity.rb** file.

For convenience, we have included the file here :)  :

```Ruby
```



## Add the game resources


## Try it!

Build, install and run the application

```
rake install start
```

You should now se a simple pad-and-ball game.

Enjoy!