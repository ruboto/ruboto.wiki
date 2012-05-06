## Why use Ruboto IRB?

* If you have an Android device, you can start playing with Android & Ruboto without setting a development environment.

* If you are learning Android or learning a new portion of the Android API, you can experiment with small amounts of code to get a feel for how it works.

* If you're starting a new app, you can develop and rapidly refine your code without recompiling and redeploying an apk. 

## Getting Code into Ruboto IRB

For Ruboto IRB to do any good, you'll need code on the device. There are multiple ways to accomplish this:

* Enter code directly into the IRB text field or into the editor. This method is limited on any device by the quality of your keyboard (and selection tool).

* Push scripts to the device. This requires some mechanism for pushing the scripts (e.g., adb, Wifi File Explorer, etc.). 

* Pull scripts onto the device. Again, this requires a mechanism. This can be a simple script that pulls scripts from a remote location (e.g., Dropbox, website).

* By far the most efficient solution is to use the demo-irb-server.rb script to interact directly with the device. 

### demo-irb-server.rb

Running demo-irb-server.rb starts up a web server on the device. If the device is attached to a wifi network, then browsing to the device's address (port 8005). The server provides several features:

* Home(eval): Evaluate a chunk of code and receive any output along with the return value.



## Using Ruboto IRB on an emulator

## Warnings