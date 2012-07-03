New in version 0.6.0:

Features:

* Issue #143 Move Ruboto Rake tasks to rakelib/ruboto.rake and let Rakefile be project specific
* Issue #155 Switch default compatibility level to Ruby 1.9
* Issue #156 Set default target to Android 2.2 api level 8
* Issue #158 On-device generation of Java subclasses
* Issue #168 Make exception from scripts propagate to the caller for debug packages
* Issue #169 Enable running tests not on UI thread.

Bugfixes:

* Issue #172 ruboto update of BroadcastReceiver adds new_with_callbacks call even if it exists

Support:

* Issue #152 Ruboto release 0.5.3 build tool fails
* Issue #160 Failed to create new project
* Issue #161 More helpful error reporting in app creation process

Documentation:

* Issue #159 non constant values


You can find a complete list of issues here:

https://github.com/ruboto/ruboto/issues?state=closed&milestone=12



* Issue #103 [Java] [internal] Redefine Script.java public interface
* Issue #144 [bug] [Java] Printing stack traces fails
* Issue #147 [feature] Class oriented definition of activities, services, broadcast receivers and callback objects
* Issue #151 [internal] Stop releasing the ruboto-core compatibility gem
* Issue #173 [bug] Default icon name has changed for Android 4
* Issue #179 [documentation] Ensure SpyCam example picture is rotated correctly when the device is rotated (portrait/landscape)
* Issue #180 [feature] [support] Stop support for upgrading from Ruboto 0.1.0 and older
* Issue #181 [internal] Stop support for developing Ruboto with Android SDK 13 and older
* Issue #184 [feature] [support] Drop support for JRuby 1.5.6 and JRuby 1.6.2
* Issue #185  * Issue #184 Drop support for JRuby 1.5.6 and JRuby 1.6.2
* Issue #187  Issue #147 Class oriented definition of activities, services, broadcast receivers and callback objects
* Issue #190  Class oriented definition of activities and services
* Issue #192  * Issue #147 Class oriented definition of activities, services, broadcast receivers and callback objects
* Issue #194 [feature] Update AndroidManifest.xml when project.properties files is changed
* Issue #197 [feature] [Java] Support signing APKs with Java 7
* Issue #198 [feature] Support for running Ruboto tests on Android 4.1 api level 16
* Issue #200  * Issue #103 Split Script responsibilities into JRubyAdapter and Script.
* Issue #202  * Tightened the public API of JRubyAdapter and Script