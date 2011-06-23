* Is ruboto-core useable for making applications now?

> Yes.

* Does ruboto expose the complete Android API?

> Yes, as far as we know.

* Can I use Java source in a ruboto project? / Can I add ruby source to a Java Android project?

> Yes.  A ruboto project *IS* an Android Java project.  You can choose which parts of the app  you want to write in Ruby, and which parts you want to write in Java.  Developing in Ruby allows you a quick development cycle and more maintainable code, while developing in Java allows for higher performance.

* Does ruboto support JIT compilation to Dalvik byte code?

> headius: It does not yet, but I have experimented with doing so.  It's tricky because it needs to JIT to JVM bytecode and then recompile that to dex bytecode, so it has to ship the dx library with the app with an increased footprint.  The library I have is 747k.  I don't know if it's all needed or if some could be stripped out.  I got as far as creating a wrapper library to drive dx ( [[https://github.com/headius/dexclient]] ).  I believe it's doable...and I think it would make a tremendous diff in straight-line performance.  The big area where dalvik seems to be weak is in the perf of object allocation and GC, which jitting helps reduce a lot.  Performance increase could be *more* than on hotspot, since dalvik doesn't optimize interpreter and stuff as well.
>
> Generation of Dalvik byte code is being tracked at [[http://code.google.com/p/android/issues/detail?id=6322]].

* How fast does a ruboto app start up?

> On an HTC Desire HD a progress dialog or flash is displayed within a second and your ruboto-core based app is available in less than 10 seconds.  Work is being done on improving ruboto app startup time.

* How big is the footprint of the Ruboto runtime?

> For ruboto core 0.0.3 a "Hello World" type application (apk) is about 3.4M compressed. The uncompressed application installed on the device is about 10MB.  Adding the dx library for JIT compilation would add up to 747KB.  The footprint can definitely be reduced, with a bit of work, though.  There's a lot of stuff many people wouldn't use in an app, like yaml, zlib, readline.  To reduce the application size, we could add a simple analysis of the required libraries, and only package those that are required.  What the simple analysis does not catch must be required more explicitly.  Maybe do the analysis when running tests, or maybe run the app in an emulator and see what libraries are actually loaded.
