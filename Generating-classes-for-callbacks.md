_Note: This is page describes new code that has been checked into github, but is not yet available in a released version or Ruboto or Ruboto IRB._

The biggest challenge in Ruboto is getting Java code to call into Ruby code when appropriate. For example, if your UI contains a button (Java instance of android.widget.Button), you'll what to know when that button is pressed. This is done by registering an instance of a class implementing the Java interface android.widget.OnClickListener by calling the button's setOnClickListener method. JRuby actually makes this easy in the majority of cases by automatically handling single method interfaces through simple Ruby Procs:

```ruby
button.setOnClickListener(proc do |view|
  # Do something
end)
```

Many interfaces only have a single method, so JRuby helps out significantly. There are two situations where we need more: 1) When an interface has multiple methods, and 2) when we need callbacks from objects (e.g., an Activity's life cycle or a View's onDraw method). Until recently, these special callback classes were generated on a development machine and then compiled into your app (e.g., RubotoView subclasses View and provides callback hooks we can attach Ruby code to). This method still works, but it causes two problems: 1) Each time you want another class, you have to recompile it into your app; and 2) these classes have to be generated without knowing what level of Android they will be running on (new methods are being added or deprecated). The new solution is to generate the necessary classes on the device using the [dexmaker project](http://code.google.com/p/dexmaker/). 

I'll use [Ruboto IRB's demo-camera.rb](https://github.com/ruboto/ruboto-irb/blob/master/assets/demo-scripts/demo-camera.rb) as an example. The camera demo uses an interface (android.view.SurfaceHolder.Callback) with three methods (we only need callbacks from two of them). Here's how you'd do it before:

Create a class that implements the interface and compile it into your app:

```
ruboto gen interface android.view.SurfaceHolder$Callback --name your.package.MySurfaceHolderCallback
```

In your script, you needed to import the new class:

```ruby
ruboto_import "your.package.MySurfaceHolderCallback"
```

ruboto_import does two things: 1) actually imports the class so you can access it as a constant (MySurfaceHolderCallback), and 2) sets up the class to handle callbacks. You now needed to use it by defining the callback methods:

```ruby
@holder_callback = MySurfaceHolderCallback.new_with_callbacks do
  def on_surface_created(holder)
    # Do Something
  end

  def on_surface_destroyed(holder)
    # Do Something
  end
end
```

@holder_callback is now an instance MySurfaceHolderCallback with two ruby methods that will get called when appropriate. You then register this instance with your SurfaceView in your activity's on_create mehtod:

```ruby
@surface_view = SurfaceView.new(self)
@surface_view.set_on_click_listener(proc{|v| take_picture})
@surface_view.holder.add_callback @holder_callback
# Other config
```

More soon...