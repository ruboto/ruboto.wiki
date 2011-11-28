Place to discuss the goals and design options of the Ruboto API.

# Goals: 

1. Open up the entire Android API to Ruby
1. Keep the Android part of the experience similar to the Android/Java side (take advantage of Android documentation and samples)
1. Use standard Ruby components wherever possible to make the experience natural for Ruby programmers
1. Minimize Java code (i.e., not forced to generate and compile too many Java classes just to make Ruby code work) 
1. Design code to work in both Ruboto IRB and Ruboto Core (as few changes as possible), so code can be prototyped in IRB and then deployed through Core.
1. When the Android API is sufficiently cumbersome, add an optional wrapper that is more Ruby-like.

## Specific Issues to Explore
* Standard Callbacks
* Intent Fired Contexts: Activity and Service
* Special Case: BroadcastReceiver
* Start Up
* Building UIs
* Preferences

# Standard Callbacks 
### Problem
There are many situations where we need Java code to pass control over to Ruby. This is the primary problem that Ruboto needs to solve. Since we cannot generate Java classes on the fly, we must create Java classes that we can instruct to pass control back to Ruby. This includes:

* Most "on" methods in classes like Activity, Service, and View
* All methods for interfaces (JRuby handles interfaces with a single method with a simple Proc)
* Abstract methods in classes and abstract classes

### Example
For this example we'll use the android.opengl.GLSurfaceView.Renderer interface. A full demo using this interface can be found in [Ruboto IRB's demo-opengl.rb](https://github.com/ruboto/ruboto-irb/blob/master/assets/demo-scripts/demo-opengl.rb).

```
ruboto gen interface android.opengl.GLSurfaceView.Renderer --name RubotoGLSurfaceViewRenderer
```

This opens up the three methods in the interface for calling back into Ruby:

* onDrawFrame
* onSurfaceChanged
* onSurfaceCreated

### Current Solution

* handle_<something> sets up the callback
* Ruboto takes the block passed to the handle method and assigns it to the Java instance
* After handle_surface_changed is called, calls to the Java-side method onSurfaceChanged will execute the block passed to handle_surface_changed. 
* You do not have to define block for all of the Java methods. If you do not call the handle, then Ruby will not be notified when the Java method is called. 
* Note: the blocks are associated with a single instance of RubotoGLSurfaceViewRenderer. If you need a second instance, just create it and execute handle calls for that instance.
* Problems:
    * Violates Goal #3: Using ruby method calls to set up methods instead of the more standard "def"
    * Violates Goal #2: The relationship between handle call and Java method is not clear (e.g., some callbacks do not start with "on")

```ruby
ruboto_import "<mypackage>.RubotoGLSurfaceViewRenderer"

@renderer = RubotoGLSurfaceViewRenderer.new

@renderer.handle_draw_frame do |gl|
  # Some code
end

@renderer.handle_surface_changed do |gl, width, height|
  # Some code
end

@renderer.handle_surface_created do |gl, config|
  # Some code
end
```

### Proposed Solution

* Create a new_with_callbacks class method that takes a block with callback method definitions
    * Create a new instance and evaluate the block on the instance 
    * Use standard ruby def to define methods
    * Call a method to configure the callback methods (i.e., let the Java instance know about them)
* Problems:
    * Violates Goal #3 (although much less the current approach):Using new_with_callbacks and instance_eval instead of the more standard "class <<" (but does accomplish everything in one call)

```ruby
ruboto_import "<mypackage>.RubotoGLSurfaceViewRenderer"

@renderer = RubotoGLSurfaceViewRenderer.new_with_callbacks do
  def on_draw_frame(gl)
    # Some code
  end

  def on_surface_changed(gl, width, height)
    # Some code
  end
    
  def on_surface_created(gl, config)
    # Some code
  end
end
```

### Other Options

* Define methods on a Ruby class instead of an instance
    * If we could just subclass a Java class in JRuby, then this would be a great solution. It seems to work outside of Android (need to experiment more), but I get an error when creating the new instance on Android.
    * Without this, we require a unique Java class for each use.
    * May need to modify callback Java classes to load a script.
    * Need to tell the Java instance about the callback methods defined (or remove the need for this step) 
    * Problems:
        * Violates Goal #4: Requires recompiling for each new class
        * Violates Goal #5: Code will not run on both IRB and Core
        * (?) Violates Goal #3: I don't know a good way to set up callbacks without creating messy Ruby
* Define callback methods on a Ruby module
    * Include the module on an instance
    * Set up callbacks during include
    * Problem: still not very standard Ruby

# Intent Fired Contexts: Activity and Service
### Problem
In one sense, Activities and Services are similar to other callback classes and need to be configured to call into the script engine when Java methods are called. Activities and Services pose a special challenge. though, because we do not instantiate them directly. Instead, we fire an Intent and Android takes care of creating an an instance for us. This means that, in addition to the standard callback problems above, we have the following problems:

* Need to tie methods to instances that we may not yet have a pointer.
* These are not classes that could be created on the fly because they need to be declared in the Manifest.
* Note: BroadcastReceiver does not really fit with Activities and Services because we can instantiate them directly.

### Current Solution

* start_ruboto_activity was created for Ruboto IRB.
    * Takes a block containing code that save to later be evaluated on the new instance
    * Fires an Intent to create a new RubotoActivity
    * The new RubotoActivity calls back (initialize_activity) so the instance is known
    * The block is evaluated on the new instance
* handle_create was created for ruboto core
    * Evaluates a block on a new Activity or Service
    * Assumes the instance exists before the code is loaded and evaluated (i.e., Activities or Services created by ruboto core)
* Problems:
    * Two similar but not equal way to set up callbacks
    * Not ideal to use method/block to define callback methods instead of a class

More soon...