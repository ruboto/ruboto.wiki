# Detect and display the connected WIFI network

# Setup

* Install Java
* Install Android SDK
* Install JRuby
* Install the ruboto-core gem
  > jruby -S gem install ruboto-core
* Generate application
  > jruby -S ruboto gen app --package org.ruboto.examples.wifidetector --path wifi_detector --name WifiDetector --target android-8 --min_sdk android-8 --activity WifiDetectorActivity

# Package and deploy

* Generate the development apk
  > jruby -S rake
* Start the emulator
  > &lt;path to your android-sdk&gt;/tools/android
* Install the apk into your emulator


# Now what?

I just started writing this.   More to come.
