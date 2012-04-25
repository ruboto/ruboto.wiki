This is an example of using Activities and Intents within a ruboto application. We will launch a main Activity, and then use an Intent to drive the Android camera Activity and return a result.  Then we will display the resulting image with a separate GraphicsView based Activity.

Note: This example uses 'ruboto/generate' code. This code will be released soon. Until it's release, you can generate your own GraphicsView using:

```
ruboto gen subclass android.view.View --name GraphicsView --method_base on
```

And then import it using:

```ruby
ruboto_import_widget :GraphicsView, "org.myname.example"
```

## Prerequisites

* You should have completed the [[Getting started with Ruboto]] tutorial.
* A connected Android device with display and camera.

## Generate the project

For this tutorial generate a new ruboto project generated called example:

```
ruboto gen app --name=example --target=android-8 --package=org.myname.example --activity=Example
```

Our main activity will be called Example.

example.rb

```ruby
require 'ruboto/activity'
require 'ruboto/widget'
require 'ruboto/generate'

ruboto_import_widgets :TextView, :LinearLayout, :Button
ruboto_generate_widget("android.view.View" => "#{$package_name}.GraphicsView")

java_import 'android.content.Intent'
java_import "android.util.Log"
java_import 'android.provider.MediaStore'
java_import 'android.net.Uri'
java_import 'android.graphics.BitmapFactory'
java_import 'android.graphics.Rect'
java_import 'android.util.Log'

$activity.start_ruboto_activity("$activity_example") do
  def on_create(bundle)
    setTitle 'Image Capture'

    self.content_view = linear_layout(:orientation => :vertical) do
      @text_view = text_view :text => "Welcome"
      button :text => "Capture", :width => :wrap_content, :on_click_listener => @on_capture_click
      button :text => "Edit", :width => :wrap_content, :on_click_listener => @on_edit_click
    end
  end

  def on_activity_result(requestCode, resultCode, data)
    Log.i("EXAMPLE", "back from activity camera!")
    edit
  end
  
  @on_capture_click = proc do |view|
    capture_intent = Intent.new(MediaStore::ACTION_IMAGE_CAPTURE)
    capture_intent.putExtra(MediaStore::EXTRA_OUTPUT, Uri.fromFile(java.io.File.new("/sdcard/123.jpg")))
    startActivityForResult(capture_intent, 1)
  end

  @on_edit_click = proc do |view|
    edit
  end

  def edit
    start_ruboto_activity("$activity_example_edit") do
      def on_create(bundle)
        setTitle 'Edit'
    
        Log.i("EXAMPLE", "EDIT ACTIVITY STARTING")
        @surface_view = graphics_view
    
        @surface_view.initialize_ruboto_callbacks do
          def on_draw(canvas)
            mBitmap = BitmapFactory.decodeFile("/sdcard/123.jpg")
            mBitmap2 = android.graphics.Bitmap.createScaledBitmap(mBitmap, width, height, false)
            canvas.drawBitmap(mBitmap2, nil, Rect.new(0,0, width, height), nil)
          end
        end
    
        self.content_view = @surface_view
      end
    end
  end
end
```

start_ruboto_activity is Ruboto's equivalent of Android's startActivity. It handles the creation of an Intent to launch a new RubotoActivity (or attaches to one that already exists), and executes the block provided on the new RubotoActivity (i.e., self is the new activity). The "on" methods defined inside the block become singleton methods attached to the equivalent methods of the activity. 

We have setup this main activity to call two other activities.  One is the Android provided MediaStore::ACTION_IMAGE_CAPTURE. The second opens the edit activity (a second RubotoActivity). 

That's all!  Install the application and try it out.  

```
rake install start
```

NOTE: You may have difficulty running this on an Emulator because of bugs with the Emulator VS. the Android API's MediaStore::ACTION_IMAGE_CAPTURE.  Run this on a real device and it won't crash.

Have fun!