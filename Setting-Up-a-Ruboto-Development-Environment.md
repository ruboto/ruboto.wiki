# Setting Up a Ruboto Development Environment

## Prerequisites

You should be familiar with the command line of your system.  This tutorial has been tested with the following setups

**Platform** | **JDK**  |**JRuby**| **ruboto**|**ant**|**Device**|**API level**|**Tester**|
------------ |----------|---------|-----------|-------|----------|-------------|----------|
  Win XP     | 1.6.0_35 |  1.7.3  | 0.10.2     | 1.8.4 | Bluestacks | android-8   |[ashes999](https://github.com/ashes999)|
  OS X       | 1.6.0_37 | 1.6.7   | 0.10.1    | 1.8.2 | emulator | android-16  |[0rca](https://github.com/0rca)|
Gentoo       | 1.7.0_03 |  1.6.7  | 0.5.4     | 1.8.1 | emulator | android-7   |[jinleileiking](https://github.com/jinleileiking)|
Ubuntu 11.10 | 1.6.0_23 |  1.6.5  | 0.5.1     | 1.8.2 |Chromebook| android-12  |rscottm|
Win7         | 1.7.0    |  1.6.4  | 0.4.0     | 1.8.2 | emulator | android-13  |[rsperberg](https://github.com/rsperberg)|
Ubuntu 10.04 | 1.6.0_20 |  1.6.4  | 0.4.0     | 1.8.2 | ZTE Blade| android-10  |[Demizide](https://github.com/demizide)|

## Install a Ruby implementation

Ruboto works with all major implementations.  Take your pick:

* MRI http://www.ruby-lang.org/
* JRuby http://jruby.org/
* Rubinius http://rubini.us

You can download Ruby from any of these sources, or you can install them using RVM:

https://rvm.io


## Install ruboto

    gem install ruboto


## Environment setup

Since version 0.12.0, Ruboto has a "setup" command:

```bash
ruboto setup
```

It should download and install the components needed for Android and Ruboto development.

Older guides for setting up the environment are here:

* [[Environment setup for Ubuntu]]
* [[Environment setup for Gentoo]]
* [[Environment setup for Windows]]

## Environment Check

* If it's not on your system already, install the JDK from [[http://www.oracle.com/technetwork/java/javase/downloads/index.html]].
See what version you have installed:

```
javac -version
```

* Install [[ant|http://ant.apache.org/bindownload.cgi]] if needed, version >=1.8.1 is required.
See what version you have installed:

```
ant -version
```

* Install [jruby](http://jruby.org/) if you don't already have it. JRuby has a [very easy install process](http://jruby.org/#2), or you can use [rvm](http://rvm.beginrescueend.com/) to install it.  Run to display your JRuby version:

```
jruby --version
```

* Install [the Android SDK](http://developer.android.com/sdk/index.html), including SDK platforms (Android versions) that you want your app to run on.

* In the Android SDK [installing guide](http://developer.android.com/sdk/installing.html), step 5 tells you how to optionally add the sdk's `tools/` and `platform-tools/` directory to your `$PATH`. Do that.  Make sure you have the *android*, *adb*, and *dx* commands on your path:

```
android list
adb devices
dx --version
```

* Generate an [Emulator](http://developer.android.com/guide/developing/tools/emulator.html) image unless you want to develop using your phone.

```
android -s create avd -f -n Android_4.1 -t android-16 --sdcard 64M
```

* Start your emulator unless you want to develop using your actual device. (The emulator boot hasn't completed until you see the Android home screen with icons; this might take a couple minutes.)

```
emulator -avd Android_4.1
```

## First app

### Generate it

    ruboto gen app --package org.ruboto.example.quick_start

Your project is created in the *quick_start* directory below your current directory.

    cd quick_start

### Edit the main activity

The Ruby script powering the main Activity will be in your project at `src/quick_start_activity.rb`. Open that file in your favorite text editor and make it do whatever you want. The README has a good rundown of how the scripts work, including links to examples.

### Build an .apk

When you're ready to install it on your device/emulator, run

    rake

to generate an apk at `bin/QuickStart-debug.apk`.

### Install the .apk

The easiest way is to run

    adb install -r bin/QuickStart-debug.apk

when your emulator is running/device is connected.  The two preceeding actions are combined in a single rake task:

    rake install

and we can even automatically start the app for you:

    rake install start

If you want the application completely reinstalled use:

    rake reinstall

### Run the .apk

You should click the ruboto icon to download the ruboto core apk to let the sample run.

### Updating scripts in development

When you only have changes in the Ruby source, you do not need to build and install the complete application.  The requirement is one of:

* run on an emulator
* have root access to your device
* have an sdcard in your device and give the WRITE_EXTERNAL_STORAGE permission to your application

To only update the Ruby scripts use

    rake update_scripts

To push scripts and restart the app run

    rake update_scripts:restart

This will also detect if the app is installed and will install it if it is missing.  The app will also be automatically rebuilt and installed if the Gemfile has been added or touched.

### Other install options

If you're using a device, you have other good options. You can copy the apk into your [Dropbox](http://www.dropbox.com/referrals/NTk2MzIzMDk) folder, open the Dropbox app on your device, and open the apk, which will initiate the install process. You can also upload it to a GitHub repository's downloads section, [which now gives QR's for .apk files](http://github.com/blog/665-apk-downloads-for-android-projects). Just scan the QR with the barcode scanner app on your phone.

You also have the option to mount your SD card as a drive on you machine, copy the apk to the drive, unmount the disk and use AppInstaller (free app) to install the apk.

## Testing
For each component of your app that you generate using the "ruboto" command, a test is also generated.  You run the tests with

    rake test

If your app is already installed, and you only have Ruby script changes, you can run the tests with

    rake test:quick

## More info

For more information, see [the README](https://github.com/ruboto/ruboto#readme)

For the file generated, please visit [QuickStart Ruboto Project](https://github.com/jinleileiking/ruboto-example)