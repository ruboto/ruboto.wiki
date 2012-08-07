
New in version 0.7.1:

Features:

* Issue #203 [feature] Detect if apk is installed even if it is on the sdcard.
* Issue #218 [feature] Start Ruboto Activity by class name
* Issue #219 [feature] Allow some form of inline class-based definition and start of activity
* Issue #220 [feature] [support] Support for using Ruby 1.9 and Rubinius for command line development

Bugfixes:

* Issue #207 [Java] [bug] Make "self" in a Ruby activity usable as a Context object.
* Issue #211 [Java] [bug] Make "self" in a Ruby service usable as a true android.app.Service object.
* Issue #212 [Java] [bug] Make "self" in a Ruby broadcast receiver usable as an android.content.BroadcastReceiver object.

Other:

* Issue #195  Added :margins parameter to View
* Issue #204  Add Gravity constants
* Issue #208  Make activity subclass
* Issue #213  Two issues fixed:  ruby 1.9 compatibility fix and gemspecs failed to require files.

You can find a complete list of issues here:

* https://github.com/ruboto/ruboto/issues?state=closed&milestone=11
