# Tutorial: Detect and display the connected WIFI network

# Setup

* Install Java
* Install Android SDK from [http://developer.android.com/sdk](http://developer.android.com/sdk)
    * Start the Android SDK manager under tools/android
    * Install the "platform-tools" package under "available packages".
    * Edit &lt;Android SDK HOME&gt;/platform-tools/dx
      > defaultMx="-Xmx2G"
* Install Apache Ant from [http://ant.apache.org/](http://ant.apache.org/)
* Install JRuby from [http://jruby.org/](http://jruby.org/)
* Install the ruboto-core gem
  > jruby -S gem install ruboto-core
* Start the emulator
  > &lt;path to your android-sdk&gt;/tools/android

  This may take a while.  Note:  **You cannot install the application until the emulator has started completely**.

# Package and deploy

* Generate the application
  > jruby -S ruboto gen app --package org.ruboto.examples.wifidetector --path wifi_detector --name WifiDetector --target android-8 --min_sdk android-8 --activity WifiDetectorActivity

    * If you are on windows, you may experience problems with the application generation.  If you have any trouble, download and unpack this **[prepared package](https://github.com/ruboto/ruboto-core/raw/master/examples/wifi_detector_base.zip)**.
        * Edit the file **local.properties**, and make sure the **sdk.dir** property points to your Android SDK location.
          > sdk.dir=c:/Program Files/Android/android-sdk-windows

* Install the apk into your emulator
  > cd wifi_detector

  > jruby -S rake install
  
You should see an application called WifiDetector in your application list on the emulator.
Try starting it.  You should eventually get "What hath Matz wrought?" and a button.  Clicking the button displays a short notification (toast) "Flipped a bit via butterfly".


# Do some small changes

* Change the name of the application
  * Edit the application name in res/values/strings.xml
    Change "WifiDetectorActivity" to "WifiDetector".
```xml
    <string name="app_name">WifiDetector</string>
```

* Change the title of the generated screen
  * Edit the file assets/scripts/wifi_detector_activity.rb
  * Change the line

    setTitle 'This is the Title'

    to

    setTitle 'WIFI Detector'

* Download these images and place in res/drawable-hdpi , res/drawable-mdpi , and res/drawable-ldpi .
  * ![Ruboto Logo 72x72](https://github.com/ruboto/ruboto-core/raw/master/icons/drawable-hdpi/icon.png) => res/drawable-hdpi/icon.png
  * ![Ruboto Logo 48x48](https://github.com/ruboto/ruboto-core/raw/master/icons/drawable-mdpi/icon.png) => res/drawable-mdpi/icon.png
  * ![Ruboto Logo 36x36](https://github.com/ruboto/ruboto-core/raw/master/icons/drawable-ldpi/icon.png) => res/drawable-ldpi/icon.png
 
* build and install the app with **jruby -S rake install** and verify that the application name, screen title, and application icons have changed.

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

ruboto_import_widgets :TextView, :LinearLayout, :Button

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

* build and install the app with **jruby -S rake install** and verify that WIFI connection state is displayed correctly when you press the button.


# Notify of WIFI changes

* Generate the broadcast receiver
  > jruby -S ruboto gen class BroadcastReceiver --name WifiReceiver
* Change the generated file assets/scripts/wifi_receiver.rb to

```ruby
HELLO_ID = 1;

import 'android.app.Notification'
import 'android.app.PendingIntent'
import 'android.content.Context'
import 'android.view.View'
import 'android.widget.Toast'
import 'android.util.Log'

Log.v "WifiDetector", "Woohoo!  Network event!"
Log.v "WifiDetector", $broadcast_intent.getExtras.to_s
wifi_service = $broadcast_context.getSystemService(Java::android.content.Context::WIFI_SERVICE)
ssid         = wifi_service.connection_info.getSSID
if ssid
  Toast.makeText($broadcast_context, "Connected to #{ssid}", 5000).show
  @notification_manager = $broadcast_context.getSystemService(Java::android.content.Context::NOTIFICATION_SERVICE)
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
* You should now see a toast whenever your application is running and the WIFI connection state changes.


# Detect changes in the background

* Generate a service
> jruby -S ruboto gen class Service --name WifiDetectorService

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
