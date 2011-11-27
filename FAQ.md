###  Is ruboto-core useable for making applications now?

Yes.

### Does ruboto expose the complete Android API?

Yes, as far as we know.

### Can I use Java source in a ruboto project? / Can I add ruby source to a Java Android project?

Yes.  A ruboto project *IS* an Android Java project.  You can choose which parts of the app  you want to write in Ruby, and which parts you want to write in Java.  Developing in Ruby allows you a quick development cycle and more maintainable code, while developing in Java allows for higher performance.

### Does ruboto support JIT compilation to Dalvik byte code?

headius: 

> It does not yet, but I have experimented with doing so.  It's tricky because it needs to JIT to JVM bytecode and then recompile that to dex bytecode, so it has to ship the dx library with the app with an increased footprint.  The library I have is 747k.  I don't know if it's all needed or if some could be stripped out.  I got as far as creating a wrapper library to drive dx ( [[https://github.com/headius/dexclient]] ).  I believe it's doable...and I think it would make a tremendous diff in straight-line performance.  The big area where dalvik seems to be weak is in the perf of object allocation and GC, which jitting helps reduce a lot.  Performance increase could be *more* than on hotspot, since dalvik doesn't optimize interpreter and stuff as well.

Generation of Dalvik byte code is being tracked at [[http://code.google.com/p/android/issues/detail?id=6322]].

### How fast does a ruboto app start up?

A progress dialog or splash screen is displayed within a second.  The full app is available within a few seconds.  Work is being done on improving ruboto app startup time.  We are tracking typical startup time on different devices at http://ruboto-startup.heroku.com/

### How big is the footprint of the Ruboto runtime?

For ruboto core 0.4.0 a "Hello World" type application (apk) is less than 40KB. The application installed on the device is less than 100KB.  In addition you need the Ruboto Core platform app installed, which adds just above 9MB of installed disk space.  The Ruboto Core platform app is movable to the SDCARD.  Adding the dx library for JIT compilation would add up to 747KB.

### Can apps developed with ruboto be sold on the Android Market?

Yes, like any other Android app.

### Is it possible to include JRuby within my apk in order to remove the additional steps from a user using an app?

Yes. You can include JRuby in your app in two ways:

1. Include the **--with-jruby** flag when you create your app with **ruboto gen app**
2. After generating an app you can type **ruboto update jruby --force** and the two jars will be included in your libs directory.  You will have to have the **jruby-jars** gem installed in your Ruby installation.

If you would like to remove JRuby from your app, just delete **libs/jruby-*.jar** from your project.
