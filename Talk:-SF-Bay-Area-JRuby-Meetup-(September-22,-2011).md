# Talk for the SF Bay Area JRuby Meetup

This is a working document for an upcoming talk: [SF Bay Area JRuby Meetup](http://www.meetup.com/SF-Bay-Area-JRuby-Meetup/events/30784761/)

## Plan
* Introduce Ruboto and Android
    * 3 ways to do Ruby on Android
    * Goals of Ruboto
    * Basics of Android
    * Challenges
    * Basics of Ruboto (ruboto-irb/ruboto-core, callbacks, ruboto.rb, development environment)
* Demo, Demo, Demo
    * Ruboto IRB
        * Webrick server (allow device interaction from remote machine)
        * Use server to demo several components of Android
    * Ruboto Core
        * Build and run a basic app
        * Expand and run app
        * Build release version of app 
        * Publish app to market 
* Getting Involved
    * Links
    * Key outstanding issues
    * How to get involved
* Q&A

## Introduce Ruboto and Android
* 3 ways to do Ruby on Android
    * Rhodes: Open source Ruby-based framework for cross-platform app development
    * Scripting Layer 4 Android: Simplified API for various scripting languages (including JRuby)
    * Ruboto: Goal - Make JRuby a first-class development language for Android

* Basics of Android
    * Linux kernel, Dalvik VM
    * Activity - Visual component, roughly one screen
    * Service - Background process
    * Others - BroadcastReceiver and ContentProvider
    * Intent - "I want to do something" abstraction layer
    * Manifest - Informs system about activities, services, permissions, etc.

* Challenges
    * Mobile hardware limitations
    * Dalvik VM - different byte code, stack limits
    * Passing control for callbacks to scripts
    * Excess components of JRuby
    * Android resource framework

* Basics of Ruboto
    * Ruboto IRB - App for running scripts
    * Ruboto Core - Generates apps (set up callbacks)
    * Shared
        * Core package shared on device
        * ruboto.rb - Device script encapsulating JRuby/Android intaraction

## Demo, Demo, Demo
To do

* Ruboto IRB
    * Webrick server
        * Use of stdlib
        * Use of notification
        * Use of service
        * Remote access
    * Intents: Opening 3rd-party apps
        * Camera

```ruby
            $activity.startActivity(
                Java::android.content.Intent.new(
                    Java::android.provider.MediaStore::ACTION_IMAGE_CAPTURE))
```


        * Map
        * Browser
    * Activity:
        * Domo Arigato, Mr. Ruboto
        * Slightly more complex 
        * Camera/Picture
        * Open GL
        * Multiple Activities
    * Accessing device features
        * Sensors
        * Receiving broadcasts
        * Voice input
* Ruboto Core
    * Development requirements
        * JDK & Ant
        * Ruby, Rubygems, Rake
        * Android SDK & Platforms
        * Gems: ruboto-core & jruby-jars
        * Path: JDK, Ant, Andorid, Gems bin
    * Generating the basic app
    * TODO: Pick a script package for market
    *
## Getting Involved
To do
