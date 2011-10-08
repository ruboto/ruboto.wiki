Place to discuss the goals and design options of the Ruboto API.

# Goals: 
* Open up the entire Android API to Ruby
* Keep the Android part of the experience similar to the Android/Java side (take advantage of Android documentation and samples)
* When the Android API is sufficiently cumbersome, add an optional wrapper that is more Ruby-like.
* Use standard Ruby components wherever possible to make the experience natural for Ruby programmers
* Minimize Java code (i.e., not forced to recompile to expand app) 
* Design code to work in both Ruboto IRB and Ruboto Core (as few changes as possible)

# Specific Issues to Explore
* Standard Callbacks
* Intent Fired Contexts: Activity and Service
* Start Up
* Building UIs

# Standard Callbacks 
### Problem
There are many situations where we need the Java side to pass control over to Ruby. This is the primary problem that Ruboto needs to solve. Since we cannot generate Java classes on the fly, we must create Java classes that we can instruct to pass control back to Ruby. This includes:

* Most "on" methods in classes like Activity, Service, and View

* All methods for interfaces

More soon


### Current Solution
Todo

### Proposed Solution
Todo

### Other Options
Todo

# Intent Fired Contexts: Activity and Service
Todo

# Start Up
Todo

# Building UIs
Todo
