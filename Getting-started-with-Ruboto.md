# Getting started with Ruboto

## Prerequisites

You should be familiar with the command line of your system.  This tutorial has been tested with the following setups

**Platform** | **JDK**  |**JRuby**| **ruboto**|**ant**|**Device**|**API level**|**Tester**|
------------ |----------|---------|-----------|-------|----------|-------------|----------|
Gentoo       | 1.7.0_03  |  1.6.7  | 0.5.4     | 1.8.1 | emulator | android-7   |[jinleileiking](https://github.com/jinleileiking)|
  OS X       | 1.6.0_29 |1.7.0.dev| 0.5.2.rc.1| 1.8.2 | emulator | android-10  |[donv](https://github.com/donv)|
Ubuntu 11.10 | 1.6.0_23   |  1.6.5  | 0.5.1     | 1.8.2 |Chromebook| android-12  |rscottm|
Win7         | 1.7.0    |  1.6.4  | 0.4.0     | 1.8.2 | emulator | android-13  |[rsperberg](https://github.com/rsperberg)|
Ubuntu 10.04 | 1.6.0_20 |  1.6.4  | 0.4.0     | 1.8.2 | ZTE Blade| android-10  |[Demizide](https://github.com/demizide)|
  OS X       | 1.6.0_26 |  1.6.4  | 0.4.0.rc.4| 1.8.2 | emulator | android-10  |[donv](https://github.com/donv)|
  OS X       | 1.6.0_24 |  1.6.2  | 0.2.0     | 1.8.1 | emulator | android-7   |[donv](https://github.com/donv)|
WinXP SP3    | 1.6.0_24 |  1.6.1  | 0.1.1     | 1.8.2 | emulator | android-7   |
  OS X       | 1.6.0_24 |  1.6.0  | 0.1.0     |   ?   | emulator | android-7   |
Ubuntu 10.10 | 1.6.0_24 |  1.6.0  | 0.1.0     | 1.8.0 | emulator | android-7   |
Ubuntu 11.04 | 1.6.0_22 |  1.6.2  | 0.1.0     | 1.8.1 | emulator | android-7   |

## Clean Environment Setup (Ubuntu)

This is a basic environment set up from a clean build of Ubuntu (tested on 10.04 LTS and 11.04). 

* First install Java and Ant:

```
sudo apt-get -y install default-jdk ant
```

* Then install Ruby, Rubygems, and Rake:

```
sudo apt-get -y install ruby rubygems rake
```

* If you're running a 64bit install of Ubuntu, you'll need the 32bit libs:

```
sudo apt-get -y install ia32-libs
```

* Determine the current Android SDK revision and install location, then install Android:

```
ANDROID_REVISION=18
ANDROID_LOCATION=/usr/local/lib

cd $ANDROID_LOCATION 
sudo wget http://dl.google.com/android/android-sdk_r$ANDROID_REVISION-linux.tgz
sudo tar --no-same-owner -xzvf android-sdk_r$ANDROID_REVISION-linux.tgz
sudo chmod -R a+xr android-sdk-linux
sudo rm android-sdk_r$ANDROID_REVISION-linux.tgz
sudo $ANDROID_LOCATION/android-sdk-linux/tools/android update sdk -u -t platform-tool
sudo $ANDROID_LOCATION/android-sdk-linux/tools/android update sdk -u -t platform
```

* Finally, add binary locations to PATH for Android and Rubygems:

```
cd ~
echo -e "\n##############################################\n#\n# PATH Additions\n#\n\n"  >> .bashrc
echo "ANDROID_HOME=$ANDROID_LOCATION/android-sdk-linux" >> .bashrc
echo "RUBY_GEM_HOME=/var/lib/gems/1.8" >> .bashrc
echo -e "PATH=$""PATH:$""ANDROID_HOME/tools:$""ANDROID_HOME/platform-tools:$""RUBY_GEM_HOME/bin\n" >> .bashrc
source .bashrc
```

* Note: You run the android binary for multiple reasons (generate projects, create emulators, download platforms). If you're downloading platforms, run android as root. 

## Clean Environment Setup (Gentoo)


* emerge oracle-jdk-bin android-sdk-update-manager
* Install rvm 
* rvm install jruby
* gem install ruboto
* run android install the android-sdk.

## Clean Environment Setup (Windows)

This is a basic environment set up from a clean build of Windows 7. I used the trial version (Windows 7 Enterprise) and installed it in a VMWare Player. 

* First, decide where you want to install software. Many installer packages will default to installing in C:\Program Files, but others will avoid that to avoid problems with spaces in path names or way Windows deals with large file name. I prefer to avoid the problem and force a common simple path. I'll use c:\dev for this setup.

* Install Ruby. You've got a bunch of options for getting ruby. I'll use the [RubyInstaller](http://rubyinstaller.org/downloads/). Download and run the desired installer and make sure you change the default install location. This installer will update the PATH for you. I used the following installer:

```
http://rubyforge.org/frs/download.php/75107/rubyinstaller-1.8.7-p352.exe
```

* Install Rake. Rubygems comes with the installer, but you'll need to get rake:

```
gem install rake
```

* Install the [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Again, change the default install location. I typically create a java directory to put the JDK and JRE inside.  I used the following installer:

```
http://download.oracle.com/otn-pub/java/jdk/6u26-b03/jdk-6u26-windows-i586.exe
```

* Install [Ant](http://ant.apache.org/bindownload.cgi). Select a mirror to download from. Here you're just downloading an archive, so you'll need to extract it into C:\dev.  I used the following archive:

```
http://www.eng.lsu.edu/mirrors/apache/ant/binaries/apache-ant-1.8.2-bin.zip
```

* And now get [Android](http://developer.android.com/sdk/index.html). I ended up just using the archive. The installer failed to find the JDK I had installed (even when it was in the PATH), so I'm guessing it just checks the default installation location. Extract the archive into c:\dev. Open up the android-sdk_r15-windows directory and move the android-sdk-windows directory up into c:\dev, and then remove android-sdk_r15-windows.  I used the following archive:

```
http://dl.google.com/android/android-sdk_r15-windows.zip
```

* Add the following information to your Environment (Start -> Computer -> Properties -> Advanced system settings -> Environment Variables...):

```
DEV_HOME=c:\Dev
ANDROID_HOME=%DEV_HOME%\android-sdk-windows
JAVA_HOME=%DEV_HOME%\Java\jdk1.6.0_26
ANT_HOME=%DEV_HOME%\apache-ant-1.8.2
ANT_OPTS=-Xmx256M
```

* And append the following to your Environment's PATH (Ruby has already been added by the installer):

```
;%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools;%JAVA_HOME%\bin;%ANT_HOME%\bin
```

* Run android and install the tools and platforms or run from the command line:

```
android update sdk -u -t platform-tool
android update sdk -u -t platform
```

## Environment Check

* If it's not on your system already, install the JDK from [[http://www.oracle.com/technetwork/java/javase/downloads/index.html]].  See what version you have installed:

```
javac -version
```

* Install [[ant|http://ant.apache.org/bindownload.cgi]] if needed, version >=1.8.1 is required. See what version you have installed:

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
android -s create avd -f -n Android_2.1 -t android-7 --sdcard 64M
```

* Start your emulator unless you want to develop using your actual device. (The emulator boot hasn't completed until you see the Android home screen with icons; this might take a couple minutes.)

```
emulator -avd Android_2.1
```

## Install ruboto and jruby-jars

    gem install ruboto
    gem install jruby-jars

Or if you want to install it with JRuby

    jruby -S gem install ruboto
    jruby -S gem install jruby-jars

## First app

### Generate it

    ruboto gen app --package org.ruboto.example.quick_start --target android-7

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

    rake install:clean start

*Note:* Before the release of ruboto-core 0.4.1, an emulator was unable to download the RubotoCore platform apk from the Android Market. See the discussion thread [Where is the RubotoCore.apk other than the market?](http://groups.google.com/group/ruboto/browse_thread/thread/35f7c3c357a94ff3) for information on installing the RubotoCore platform apk manually.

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