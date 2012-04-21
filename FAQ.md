###  Is Ruboto useable for making applications now?

Yes.

### Does Ruboto expose the complete Android API?

Yes, as far as we know.

### Can I use Java source in a Ruboto project? / Can I add ruby source to a Java Android project?

Yes.  A Ruboto project *IS* an Android Java project.  You can choose which parts of the app  you want to write in Ruby, and which parts you want to write in Java.  Developing in Ruby allows you a quick development cycle and more maintainable code, while developing in Java allows for higher performance.

### Does Ruboto support JIT compilation to Dalvik byte code?

No, not yet.  There is a Google Summer of Code 2012 project underway to explore this.

Right now we have the dexmaker.jar based Dalvik byte code generation which is used for generating subclasses of Java classes.  This will be used for JIT compilation in the future.

### How fast does a Ruboto app start up?

A progress dialog or splash screen is displayed within a second.  The full app is available within a few seconds.  Work is being done on improving Ruboto app startup time.  We are tracking typical startup time on different devices at http://ruboto-startup.heroku.com/

### How big is the footprint of the Ruboto runtime?

For ruboto-core 0.4.0 a "Hello World" type application (apk) is less than 40KB. The application installed on the device is less than 100KB.  In addition you need the Ruboto Core platform app installed, which adds just above 9MB of installed disk space.  The Ruboto Core platform app is movable to the SDCARD.  Adding the dx library for JIT compilation would add up to 747KB.

### Can apps developed with Ruboto be sold on the Android Market?

Yes, like any other Android app.

### Is it possible to include JRuby within my apk in order to remove the additional steps from a user using an app?

Yes. You can include JRuby in your app in two ways:

1. Include the **--with-jruby** flag when you create your app with **ruboto gen app**
2. After generating an app you can type **ruboto update jruby --force** and the two jars will be included in your libs directory.  You will have to have the **jruby-jars** gem installed in your Ruby installation.

If you would like to remove JRuby from your app, just delete **libs/jruby-*.jar** from your project.
