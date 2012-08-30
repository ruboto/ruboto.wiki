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
ruboto gen subclass android.opengl.GLSurfaceView.Renderer --name RubotoGLSurfaceViewRenderer --method_base all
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
* Leave handle method set up in ruboto/legacy.rb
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
In one sense, Activities and Services are similar to other callback classes and need to be configured to call into the script engine when Java methods are called. Activities and Services pose a special challenge. though, because we do not instantiate them directly. Instead, we fire an Intent and Android takes care of creating an instance for us. This means that, in addition to the standard callback problems above, we have the following problems:

* Need to tie methods to instances that we may not yet have a pointer.
* These are not classes that could be created on the fly because they need to be declared in the Manifest.
* Note: BroadcastReceiver does not really fit with Activities and Services because we can instantiate them directly.

### Current Solution

* start_ruboto_activity was created for Ruboto IRB.
    * Takes a block containing code that (save to later be evaluated on the new instance)
    * Fires an Intent to create a new RubotoActivity
    * The new RubotoActivity calls back (initialize_activity) so the instance is known
    * The block is evaluated on the new instance
    * Also takes care of a few other things (setting a global variable for the new instance, configures a theme, works with other activities like RubotoDialog and RubotoPreferenceActivity
    * setup_content is a special method called during create. It returns a view hierarchy that gets passed to setContentView.
    * Also, has special code to allow an activity to automatically handle clicks for Buttons, ImageButtons, ListViews, and Spinners
* handle_create was created for ruboto core
    * Evaluates a block on a new Activity or Service
    * Assumes the instance exists before the code is loaded and evaluated (i.e., Activities or Services created by ruboto core)
* handle_receive
    * Created for BroadcastReceiver
* Problems:
    * Two similar but not equal way to set up activities
    * Use of handle_create to set up other handle methods is awkward
    * Not ideal to use method/block to define callback methods instead of a class
    * Don't really need to set up BroadcastReceivers this way because we can instantiate them directly
    * setupContent is not really needed and is not very natural
    * Special click handlers are not needed and not very natural
* Notes:
    * We could generate separate Activity subclasses for every activity we need
        * This works but it requires recompiling the app each time you add an Activity
        * Most activities can just share RubotoActivity
        * Only need to generate a separate subclass when you need a unique configuration in the manifest

```
$activity.handle_create do |bundle|
  setTitle 'This is the Title'

  setup_content do
    linear_layout :orientation => LinearLayout::VERTICAL do
      @text_view = text_view :text => 'What hath Matz wrought?', :id => 42
      button :text => 'M-x butterfly', :width => :wrap_content, :id => 43
    end
  end

  handle_click do |view|
    if view.getText == 'M-x butterfly'
      @text_view.setText 'What hath Matz wrought!'
      toast 'Flipped a bit via butterfly'
    end
  end
end
```

### Proposed Solution
* Remove handle_create to be consistent with emoving other handle methods (also removing the awkwardness around using it)
* Refine start_ruboto_activity to be the way to start a new activity or attach to an existing activity
    * Closest to the Android way of starting an activity (startActivity)
    * Awkward for use with generated subclasses of RubotoActivity, but may not be as awkward as having two very different ways to work with activities
    * Remove setupContent (leave in ruboto/legacy.rb)
    * Remove special click handlers (leave in ruboto/legacy.rb)
* Create a start_ruboto_service to mirror start_ruboto_activity
    * Closest to the Android way of starting a service (startService)
* Remove handle_receive 
    * Just use the callback set up (above)
* Leave handle_create and handle_receive in ruboto/legacy.rb

```
$activity.start_ruboto_activity("$newactivity") do
  def on_create
    setTitle 'This is the Title'

    ll = linear_layout :orientation => LinearLayout::VERTICAL do
      @text_view = text_view :text => 'What hath Matz wrought?', :id => 42
      button :text => 'M-x butterfly', :width => :wrap_content, :id => 43, :on_click_listener => @handle_click
    end

    setContentView ll
  end

  @handle_click = Proc.new do |view|
    if view.getText == 'M-x butterfly'
      @text_view.setText 'What hath Matz wrought!'
      toast 'Flipped a bit via butterfly'
    end
  end
end
```

### Class Oriented Solution

[[Class Oriented Component Definition]] seeks to define an API for defining Activities, Services, BroadcastReceivers and other callback objects that is as close to the Java API as possible without regarding implementation limitations in the first phase.  That will come later.
