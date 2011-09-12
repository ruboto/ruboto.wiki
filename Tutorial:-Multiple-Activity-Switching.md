This is an example of how to use Intents with a ruboto application.  We will use an Intent to drive the Android's camera Activity and return a result.  Then we will display the resulting image with a separate GraphicsView based Activity.

## Prerequisites

* You should have completed the [[Tutorial: Getting started with Ruboto]] tutorial.
* A connected Android device with display and camera.

This tutorial has been tested with the following setups

 Platform  |    JDK   |  ant  |   Ruby   | ruboto | jruby-jars | Device        | API level | Tester |
-----------|----------|-------|----------|--------|------------|:-------------:|-----------|--------|
OS X 10.7.1| 1.6.0_26 | 1.8.2 |MRI 1.8.7 |0.4.0.rc.4|  1.6.3   | HTC Desire HD | android-10|[donv](https://github.com/donv)|

## Generate the project

For this tutorial generate a new ruboto project generated called example:

```
ruboto gen app --name=example --target=android-8 --package=org.myname.example --activity=Example
```

Our main activity will be called Example.

example.rb

```ruby
require 'ruboto.rb'
ruboto_import_widgets :TextView, :LinearLayout, :Button

java_import 'android.content.Intent'
java_import "android.util.Log"
java_import 'android.provider.MediaStore'
java_import 'android.net.Uri'
java_import 'java.io.File'
java_import 'java.io.FileNotFoundException'

$activity.handle_create do |bundle|
  setTitle 'Image Capture'
    setup_content do
    linear_layout :orientation => LinearLayout::VERTICAL do
      @text_view = text_view :text => "Welcome"
      button :text => "Capture", :width => :wrap_content
      button :text => "Edit", :width => :wrap_content
    end
  end

   handle_click do |view|
    case view.getText
    when "Capture"
      capture_intent = Intent.new(MediaStore::ACTION_IMAGE_CAPTURE)
      capture_intent.putExtra(MediaStore::EXTRA_OUTPUT, Uri.fromFile(File.new("/sdcard/123.jpg")))
      startActivityForResult(capture_intent, 1)
    when "Edit"
      i = Intent.new("android.intent.action.EDITPIC")
      startActivity(i)
    end
  end
end

$activity.handle_activity_result do |one, two, three|
  Log.i("EXAMPLE", "back from activity camera!")
  edit_intent = Intent.new("android.intent.action.EDITPIC")
  $activity.startActivity(edit_intent)
end
```

We have setup this main activity to call two other activities.  One is the Android provided MediaStore::ACTION_IMAGE_CAPTURE.  The second is our generated EDITPIC activity.

Now we will generate the code needed for our Edit Activity code.  We need a GraphicsView, and the Edit activity itself.

```
ruboto gen subclass android.view.View --name GraphicsView --method_base on
ruboto gen class Activity --name Edit
```

Now put some code in edit.rb

```ruby
require 'ruboto.rb'
ruboto_import_widgets :TextView, :LinearLayout, :Button
ruboto_import "org.myname.example.GraphicsView"

java_import 'android.content.Intent'
java_import 'android.graphics.BitmapFactory'
java_import 'android.graphics.Bitmap'
java_import 'android.graphics.Canvas'
java_import 'android.graphics.Paint'
java_import 'android.graphics.Rect'
java_import 'android.net.Uri'
java_import 'android.util.Log'
java_import 'java.io.File'
java_import 'java.io.FileNotFoundException'


$activity.handle_create do |bundle|
  setTitle 'Edit'

  setup_content do 
    Log.i("EXAMPLE", "EDIT ACTIVITY STARTING")
    @surface_view = GraphicsView.new(self)
    @surface_view.handle_draw do |canvas|
      viewWidth = @surface_view.getWidth.to_f
      viewHeight = @surface_view.getHeight.to_f
      tmpPaint = Paint.new(Paint::ANTI_ALIAS_FLAG)
      tmpPaint.setStyle(Paint::Style::STROKE)
      tmpPaint.setTextAlign(Paint::Align::CENTER)
      mBitmap = BitmapFactory.decodeFile("/sdcard/123.jpg")
      canvas.drawBitmap(mBitmap, nil, Rect.new(0,0, viewWidth, viewHeight), tmpPaint)
    end
    @surface_view
  end
end
```

Final Step.  Modify your AndroidManifest.xml file to add your EDITPIC activity.  In the <application> section:

```xml
        <activity android:name='Edit' android:label='Edit'>
          <intent-filter>
            <action android:name='android.intent.action.EDITPIC'/>
            <category android:name='android.intent.category.DEFAULT'/>
          </intent-filter>
        </activity>
```

That's all!  Install the application and try it out.  

```
rake install start
```

NOTE: You may have difficulty running this on an Emulator because of bugs with the Emulator VS. the Android API's MediaStore::ACTION_IMAGE_CAPTURE.  Run this on a real device and it won't crash.

Have fun!


