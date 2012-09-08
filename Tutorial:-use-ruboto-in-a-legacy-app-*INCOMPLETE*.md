## Goal

Use Ruby in an existing Java-based Android app.
Concepts covered:
* Add Ruboto to the existing app
* Initialise JRuby in the background.
* Call your script.
* Get the results.

## Prerequisites

You should have completed the [[Getting started with Ruboto]] tutorial.

This tutorial has been tested with the following setups

 Platform  |    JDK   |  ant  |   Ruby   |  ruboto  |RubotoCore| Device        | API level | Tester |
-----------|----------|-------|----------|----------|----------|:-------------:|-----------|--------|
OS X 10.8.0| 1.7.0_07 | 1.8.2 |MRI 1.8.7 |   0.8.1  |  0.4.7   | HTC Desire HD | android-10|[donv](https://github.com/donv)| *INCOMPLETE*

## Create the app, install, and run it

```
android create project --path legacy --package org.ruboto.example.legacy
cd legacy
ant install
```

Find the "Legacy" app on your device/emulator and start it.


## Add Ruboto to the app

```
cd ..
ruboto gen app --package org.ruboto.example.legacy
cd legacy
rake install start
```

## Initializa Ruboto at startup

## Add your script/class

## Call your script

## Use the results



Enjoy!
