## Prerequisites

You should be familiar with the command line of your system.  This tutorial has been tested with the following setups

**Platform** | **JDK**  |**JRuby**| **ruboto**|**ant**|**Device**|**API level**|**Tester**|
------------ |----------|---------|-----------|-------|----------|-------------|----------|
  Win XP     | 1.6.0_35 |  1.7.3  | 0.10.2     | 1.8.4 | Bluestacks | android-8   |[ashes999](https://github.com/ashes999)|
  OS X       | 1.6.0_37 | 1.6.7   | 0.10.1    | 1.8.2 | emulator | android-16  |[0rca](https://github.com/0rca)|

## Install a Ruby implementation

Ruboto works with all major implementations.  Take your pick:

* MRI http://www.ruby-lang.org/
* JRuby http://jruby.org/
* Rubinius http://rubini.us

You can download Ruby from any of these sources, or you can install them using a Ruby environment manager:

* rvm https://rvm.io (*nix)
* pik https://github.com/vertiginous/pik (Windows)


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

* Install [the Android SDK](http://developer.android.com/sdk/index.html), including SDK platforms (Android versions) that you want your app to run on.

* In the Android SDK [installing guide](http://developer.android.com/sdk/installing.html), step 5 tells you how to optionally add the sdk's `tools/` and `platform-tools/` directory to your `$PATH`. Do that.  Make sure you have the *android*, *adb*, and *dx* commands on your path:

```
android list
adb devices
dx -version
```

* Generate an [Emulator](http://developer.android.com/guide/developing/tools/emulator.html) image unless you want to develop using your phone.

```
android -s create avd -f -n Android_4.1 -t android-16 --sdcard 64M
```

* Start your emulator unless you want to develop using your actual device. (The emulator boot hasn't completed until you see the Android home screen with icons; this might take a couple minutes.)

```
emulator -avd Android_4.1
```