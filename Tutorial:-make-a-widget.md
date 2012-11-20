## Goal

Make a widget that can be placed on the home screen.  The widget should display some current information and respond to user interaction.

## Prerequisites

* You should have completed the [[Getting started with Ruboto]] tutorial.
* You should have read http://developer.android.com/guide/practices/ui_guidelines/widget_design.html
* You should have read http://developer.android.com/guide/topics/appwidgets/index.html
* You should have read http://developer.android.com/design/patterns/widgets.html

This tutorial has been tested with the following setups

 Platform  |    JDK   |  ant  |   Ruby   |  ruboto  |RubotoCore| Device          | API level | Tester |
-----------|----------|-------|----------|----------|----------|:---------------:|-----------|--------|
OS X 10.8.2| 1.7.0_09 | 1.8.2 |MRI 1.8.7 |0.10.0.dev|  0.4.7   |Samsung Galaxy S3| android-15|[donv](https://github.com/donv)|

## Create the app, install, and run it

Connect your device.

http://developer.android.com/shareables/app_widget_templates-v4.0.zip

```
ruboto gen app --package org.ruboto.example.widget
cd widget
rake update_scripts:restart
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)

## Download the App Widgets Templates Pack for Android 4.0

http://developer.android.com/shareables/app_widget_templates-v4.0.zip

## Declare you widget in the manifest

Add the following lines to your *AndroidManifest.xml* file, and the end of the ```application``` tag:

```
<receiver android:name="ExampleAppWidgetProvider" >
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data android:name="android.appwidget.provider"
               android:resource="@xml/example_appwidget_info" />
</receiver>
```

## Add the widget layout

```xml
<FrameLayout
  android:layout_width="match_parent"
  android:layout_height="match_parent"
  android:padding="@dimen/widget_margin">

  <LinearLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal"
    android:background="@drawable/my_widget_background">
    …
  </LinearLayout>

</FrameLayout>
```


## Take a picture

Add a new file *src/camera_helper.rb*:

```ruby
class CameraHelper
  def self.take_picture(server, camera, activity)
    activity.camera_status = "Set volume..."
    am = activity.getSystemService(android.content.Context::AUDIO_SERVICE)
    old_volume = am.get_stream_volume(android.media.AudioManager::STREAM_SYSTEM)
    am.set_stream_volume(android.media.AudioManager::STREAM_SYSTEM, 0, 0)

    activity.camera_status = "Taking picture..."
    picture_taken = false
    camera.take_picture(nil, nil) do |data, camera|
      server.camera_data = String.from_java_bytes(data)
      activity.camera_status = "Gotcha!"

      camera.start_preview
      am.set_stream_volume(android.media.AudioManager::STREAM_SYSTEM, old_volume, 0)
      picture_taken = true
    end
    sleep 0.1 until picture_taken
  end
end
```

Redeploy the application with new scripts

```
rake update_scripts:restart
```

The app should restart and show two lines of information:

```
Server: WEBrick started on http://xxx.xxx.xxx.xxx:4567/
Picture: 
```

Point a web browser to the given URL.  You should get a web page with a picture from the camera.  Click the camera to update the picture.

Enjoy!