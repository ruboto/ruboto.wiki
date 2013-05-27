Place to discuss the goals and design options of the Ruboto API.

# Goals: 

1. Open up the entire Android API to Ruby
1. Keep the Android part of the experience similar to the Android/Java side (take advantage of Android documentation and samples)
1. Use standard Ruby components wherever possible to make the experience natural for Ruby programmers
1. Minimize Java code (i.e., not forced to generate and compile too many Java classes just to make Ruby code work) 
1. Design code to work in both Ruboto IRB and Ruboto Core (as few changes as possible), so code can be prototyped in IRB and then deployed through Core.
1. When the Android API is sufficiently cumbersome, add an optional wrapper that is more Ruby-like.

## Specific Issues to Explore (__This section is out of date and needs to be reworked__)
* Standard Callbacks
* Intent Fired Contexts: Activity and Service
* Special Case: BroadcastReceiver
* Start Up
* Building UIs
* Preferences

# Standard Callbacks 
### Problem
There are many situations where we need Java code to pass control over to Ruby. This is the primary problem that Ruboto needs to solve. In most situations, we can either generate Java classes on the fly or use Ruby blocks or classes in place of Java interfaces. This does not work for objects that need to be listed in the Android manifest (e.g., Activities and Services) because those classes need to exist at compile time.

### Example
For this example we'll use the android.opengl.GLSurfaceView.Renderer interface. A full demo using this interface can be found in [Ruboto IRB's demo-opengl.rb](https://github.com/ruboto/ruboto-irb/blob/master/assets/demo-scripts/demo-opengl.rb).

```
ruboto gen subclass android.opengl.GLSurfaceView.Renderer --name RubotoGLSurfaceViewRenderer --method_base all
```

This opens up the three methods in the interface for calling back into Ruby:

* onDrawFrame
* onSurfaceChanged
* onSurfaceCreated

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
