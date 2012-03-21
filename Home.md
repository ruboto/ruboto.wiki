# Welcome to the Ruboto wiki!

# Warning!

Android SDK Release 16 has severe bugs that makes it unusable with Ruboto.  Postpone updating the **Android SDK Tools** and **Android SDK Platform-tools** packages until at least release 17.  The last OK version of the Android SDK is release 15.

There are at least two issues blocking Ruboto development with the Android SDK release 16: 

* http://code.google.com/p/android/issues/detail?id=22970
* http://code.google.com/p/android/issues/detail?id=22948

Please "star" these issues to indicate that you wish them fixed. 

You can download release 15 of the Android SDK here

* http://dl.google.com/android/android-sdk_r15-macosx.zip
* http://dl.google.com/android/android-sdk_r15-linux.tgz
* http://dl.google.com/android/installer_r15-windows.exe

Also, be warned that using **OpenJDK 7** to sign apps for release may cause trouble when the apk reaches the device. The apks are accepted by the Android Market, but when they reached the device, they are rejected with an error message:  **"The package was not signed correctly"**.


## Using Ruboto
* [[FAQ]]
* [[Tutorials and Examples]]
* [[Troubleshooting|troubleshooting]]
* [API Docs (auto-generated internals of ruboto gem)](http://rubydoc.info/gems/ruboto/)
* [[Source Code hacking]]

## Articles and Talks
* [IBM developerWorks: Ruboto: Ruby on Android](http://www.ibm.com/developerworks/web/library/wa-ruby/index.html)
* [IBM developerWorks: Rapid Android development with JRuby](http://www.ibm.com/developerworks/offers/lp/demos/summary/j-rubyandandroid.html)
* [[Talk: SF Bay Area JRuby Meetup (September 22, 2011)]]
* [Rubysource: Ruboto: Ruby’s and Android’s First Born](http://rubysource.com/ruboto-rubys-and-androids-first-born/) - *NEW!*

## Video Mentions
* [Interview with Andy Glover](http://www.app47.com/2011/09/08/app47-cto-andy-glover-interviewed-for-ibm-developerworks/) - Ruboto mentioned after 15 minutes
* [Matz's Keynote at RubyConf2011](http://confreaks.net/videos/654-rubyconf2011-keynote-ruby-everywhere) - Ruboto mentioned at 23 minutes

## Release Docs
* [[ruboto 0.5.4 release doc]]
* [[ruboto 0.5.3 release doc]]
* [[ruboto 0.5.2 release doc]]
* [[ruboto-core 0.5.0 release doc]]
* [[ruboto-core 0.4.0 release doc]]
* [[ruboto-core 0.3.3 release doc]]
* [[ruboto-core 0.3.0 release doc]]
* [[ruboto-core 0.2.0 release doc]]

## Strategy

* We will support all releases of JRuby for the last 12 months and the highest patch level of the last two minor releases, in addition to the head of the master branch.
* We will try to support as many devices as possible, and at least 90% of the current devices as described by
  http://developer.android.com/resources/dashboard/platform-versions.html.
  Android API levels 8 and older do not support automated testing, so support is based on manual testing and user feedback.  

## Contributing
* [[Ruboto API Goals and Design]]
* [[Testing Ruboto|Testing-ruboto]]
* [[Release Process]]
