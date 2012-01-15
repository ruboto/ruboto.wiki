# Welcome to the Ruboto wiki!

# Warning!

Android SDK Release 16 has severe bugs that makes it unusable with Ruboto.  Postpone updating the **Android SDK Tools** and **Android SDK Platform-tools** packages until at least release 17.  The last OK version of the Android SDK is release 15.

## Using Ruboto
* [[FAQ]]
* [[Tutorials and Examples]]
* [[Tutorial: Getting started with Ruboto]]
* [[Tutorial: Detect and display the connected WIFI network]]
* [[Tutorial: Multiple Activity Switching]]
* [[Tutorial: Using an SQLite database with ActiveRecord]]
* [[Tutorial: Generating UI elements]]
* [[Example: Spinner]]
* [[Tutorial: Get current GPS position]]
* [[Troubleshooting|troubleshooting]]
* [[Tutorial: Using Bundler]]
* [[Tutorial: Making a Spycam]] - *NEW!*
* [[Publishing to the Market]] - *NEW!*
* [[Tutorial: Using ViewInflater]] for XML GUIs - *NEW!*
* [API Docs (auto-generated internals of ruboto gem)](http://rubydoc.info/gems/ruboto/)
* [[Source Code hacking]]

## Articles and Talks
* [IBM developerWorks: Ruboto: Ruby on Android](http://www.ibm.com/developerworks/web/library/wa-ruby/index.html)
* [IBM developerWorks: Rapid Android development with JRuby](http://www.ibm.com/developerworks/offers/lp/demos/summary/j-rubyandandroid.html) - *NEW!*
* [[Talk: SF Bay Area JRuby Meetup (September 22, 2011)]] - *NEW!*

## Video Mentions
* [Interview with Andy Glover](http://www.app47.com/2011/09/08/app47-cto-andy-glover-interviewed-for-ibm-developerworks/) - Ruboto mentioned after 15 minutes
* [Matz's Keynote at RubyConf2011](http://confreaks.net/videos/654-rubyconf2011-keynote-ruby-everywhere) - Ruboto mentioned at 23 minutes

## Release Docs
* [[ruboto 0.5.3 release doc]] *DRAFT*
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
