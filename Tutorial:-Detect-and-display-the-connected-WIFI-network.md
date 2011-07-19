# Tutorial: Detect and display the connected WIFI network

## Our goal

We want to detect and display the currently connected WIFI network.  On the way we will learn how to change the app name and icon.

## Prerequisites

* You should have completed the [[Tutorial: Getting started with Ruboto]] tutorial.
* A connected Android device with WIFI capability.

This tutorial has been tested with the following setups

Platform |    JDK   |  ant  |   Ruby   | ruboto | jruby-jars | Device        | API level | Tester |
---------|----------|-------|----------|--------|------------|:-------------:|-----------|--------|
 OS X    | 1.6.0_26 | 1.8.1 |MRI 1.8.7 | 0.2.0  |   1.6.3    | HTC Desire HD | android-10|[donv](https://github.com/donv)|

# Setup

* Connect your device

# Package and deploy

* Generate the application

```
ruboto gen app --package org.ruboto.examples.wifi_detector --min_sdk android-8
```

  If you are on windows, you may experience problems with the application generation.  If you have any trouble, download and unpack this **[prepared package](https://github.com/ruboto/ruboto-core/raw/master/examples/wifi_detector_base.zip)**.
  Edit the file **local.properties**, and make sure the **sdk.dir** property points to your Android SDK location.
  Make sure you use *forward* slashes.
```
sdk.dir=c:/Program Files/Android/android-sdk-windows
```


* Install the apk into your device
```
cd wifi_detector
rake install
```

You should see an application called "Wifi Detector" in your application list on the device.
Try starting it.  You should eventually get "What hath Matz wrought?" and a button.  Clicking the button displays a short notification (toast) "Flipped a bit via butterfly".


# Do some small changes

* Change the name of the application
  * Edit the application name in res/values/strings.xml
    Change "Wifi Detector" to "My Wifi Detector".
```xml
    <string name="app_name">
        My Wifi Detector
    </string>
```

* Change the title of the generated screen
  * Edit the file ```assets/scripts/wifi_detector_activity.rb```
  * Change the line
```Ruby
    setTitle 'This is the Title'
```
    to
```Ruby
    setTitle 'My WIFI Detector'
```
* Download these images and place in res/drawable-hdpi , res/drawable-mdpi , and res/drawable-ldpi .
  * ![Ruboto Logo 72x72](https://github.com/ruboto/ruboto-core/raw/master/icons/drawable-hdpi/icon.png) => res/drawable-hdpi/icon.png
  * ![Ruboto Logo 48x48](https://github.com/ruboto/ruboto-core/raw/master/icons/drawable-mdpi/icon.png) => res/drawable-mdpi/icon.png
  * ![Ruboto Logo 36x36](https://github.com/ruboto/ruboto-core/raw/master/icons/drawable-ldpi/icon.png) => res/drawable-ldpi/icon.png
 
* build and install the app and verify that the application name, screen title, and application icons have changed.
```
rake install:clean
```

# Display WIFI state

* Add the following permissions to AndroidManifest.xml just below the **uses-sdk** tag.
```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
```

* Edit the file assets/scripts/wifi_detector_activity.rb
```ruby
require 'ruboto.rb'

include Ruboto

ruboto_import_widgets :Button, :LinearLayout, :TextView

def show_wifi_state
  wifi_service = $activity.getSystemService(Java::android.content.Context::WIFI_SERVICE)
  ssid = wifi_service.connection_info.getSSID
  if ssid
    toast "Connected to #{ssid}"
  else
    toast "Not connected to any WIFI network"
  end
end

$activity.handle_create do |bundle|
  setTitle 'WIFI Detector'

  setup_content do
    linear_layout :orientation => LinearLayout::VERTICAL do
      button :text => "Show WIFI state", :width => :wrap_content
    end
  end

  handle_click do |view|
    if view.getText == 'Show WIFI state'
      show_wifi_state
    end
  end

end
```

* build and install the app and verify that WIFI connection state is displayed correctly when you press the button.
```
rake install:restart:clean
```


# Notify of WIFI changes

* Generate the broadcast receiver
```
ruboto gen class BroadcastReceiver --name WifiReceiver
```

* Change the generated file assets/scripts/wifi_receiver.rb to

```ruby
HELLO_ID = 1;

import android.app.Notification
import android.app.PendingIntent
import android.content.Intent
import android.content.Context
import android.view.View
import android.widget.Toast
import android.util.Log

Log.v "WifiDetector", "Woohoo!  Network event!"
Log.v "WifiDetector", $broadcast_intent.getExtras.to_s
wifi_service = $broadcast_context.getSystemService(Context::WIFI_SERVICE)
ssid         = wifi_service.connection_info.getSSID
if ssid
  Toast.makeText($broadcast_context, "Connected to #{ssid}", 5000).show
  @notification_manager = $broadcast_context.getSystemService(Context::NOTIFICATION_SERVICE)
  icon                  = org.ruboto.examples.wifidetector.R::drawable::icon
  tickerText            = "In the right place!"
  notify_when           = java.lang.System.currentTimeMillis
  notification          = Notification.new(icon, tickerText, notify_when)
  context               = $broadcast_context
  contentTitle          = "You are in the right place!"
  contentText           = "You are connected to #{ssid}."
  notificationIntent    = Intent.new(context, org.ruboto.examples.wifidetector.WifiDetectorActivity.java_class)
  contentIntent         = PendingIntent.getActivity($broadcast_context, 0, notificationIntent, 0)
  notification.setLatestEventInfo(context, contentTitle, contentText, contentIntent)

  @notification_manager.notify(HELLO_ID, notification);
else
  Log.v "WifiDetector", "Removing notification."
  Toast.makeText($broadcast_context, "Not connected to any WIFI network", 5000).show
  @notification_manager.cancel(HELLO_ID)
end
```

* Insert the following code into assets/scripts/wifi_detector_activity.rb inside the **handle_create** block, just before the last **end**.  

```ruby
  handle_resume do
    @receiver = org.ruboto.examples.wifidetector.WifiReceiver.new
    filter = Java::android.content.IntentFilter.new(Java::android.net.wifi.WifiManager::NETWORK_STATE_CHANGED_ACTION)
    registerReceiver(@receiver, filter)
  end

  handle_pause do
    unregisterReceiver(@receiver)
    @receiver = nil
  end
```

* Rebuild and install the application.
```
rake install:restart:clean
```
* You should now see a toast whenever your application is running and the WIFI connection state changes.


# Detect changes in the background

* Generate a service
```
ruboto gen class Service --name WifiDetectorService
```

  This will generate the files **src/org/ruboto/examples/wifidetector/WifiDetectorService.java** and **assets/scripts/wifi_detector_service.rb**  The former will run the latter on service lifecycle events.

* Register the service in AndroidManifest.xml. Insert the following line inside the application tag
```xml
      <service android:name="org.ruboto.examples.wifidetector.WifiDetectorService" />
```

* Change the content of **assets/scripts/wifi_detector_service.rb** to this
```ruby
$service.handle_start_command do |intent, flags, startId|
  Log.i("WifiDetector", "Service command started")
  @receiver = org.ruboto.examples.wifidetector.WifiReceiver.new
  filter = Java::android.content.IntentFilter.new(Java::android.net.wifi.WifiManager::NETWORK_STATE_CHANGED_ACTION)
  $service.registerReceiver(@receiver, filter)
  Java::android.app.Service::START_STICKY
end

$service.handle_destroy do
  Log.i("WifiDetector", "Service destroyed")
  $service.unregisterReceiver(@receiver)
  @receiver = nil
end
```

* start the service by adding the following line to the end of the **handle_create** block in **assets/scripts/wifi_detector_activity.rb**
```ruby
  startService(Intent.new($activity.application_context, org.ruboto.examples.wifidetector.WifiDetectorService.java_class))
```

* Rebuild and install the application
* You should now see a toast whenever the WIFI connection state changes, regardless of if your application is showing.

# TODO

* Ensure only one instance of the main activity is active at any time
* Follow [http://www.androidcompetencycenter.com/2009/06/start-service-at-boot/](http://www.androidcompetencycenter.com/2009/06/start-service-at-boot/) to make the service start after boot.
