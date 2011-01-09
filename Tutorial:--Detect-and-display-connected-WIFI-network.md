# Tutorial: Detect and display the connected WIFI network

# Setup

* Install Java
* Install Android SDK from http://developer.android.com/sdk
* Install JRuby from http://jruby.org/
* Install the ruboto-core gem
  > jruby -S gem install ruboto-core
* Generate application
  > jruby -S ruboto gen app --package org.ruboto.examples.wifidetector --path wifi_detector --name WifiDetector --target android-8 --min_sdk android-8 --activity WifiDetectorActivity

# Package and deploy

* Start the emulator
  > &lt;path to your android-sdk&gt;/tools/android
* Install the apk into your emulator
  > jruby -S rake install
  You should see an application called WifiDetector in you application list on the emulator.
  Try starting it.  You should eventually get "What hath Matz wrought? and a button.  Clicking the button displays a short notification (toast) "Flipped a bit via butterfly".


# Do some small changes

* Change the title of the generated screen
  * Edit the file assets/scripts/wifi_detector_activity.rb
  * Change the line

    setTitle 'This is the Title'

    to

    setTitle 'WIFI Detector'

  * build and install the app with "jruby -S rake install" and verify that the title has changed.

# Display WIFI state

* Add permission to get the network state to AndroidManifest.xml
  >    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  >    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
  >    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />

* Edit the file assets/scripts/wifi_detector_activity.rb
```ruby
require 'ruboto.rb'

include Ruboto

ruboto_import_widgets :TextView, :LinearLayout, :Button

def show_wifi_state
  wifi_service = $activity.getSystemService(Java::android.content.Context::WIFI_SERVICE)
  wifi_info = wifi_service.connection_info
  if wifi_info
    toast "Connected to #{wifi_info.getSSID}"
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

  show_wifi_state
end
```

* build and install the app with "jruby -S rake install" and verify that the title has changed.


# Notify of WIFI changes

* Generate the brodcast receiver
  > jruby -S ruboto gen class BroadcastReceiver --name WifiReceiver
* Change the generated file assets/scripts/wifi_receiver.rb to

```ruby
require 'ruboto.rb'

$broadcast_receiver.handle_receive do |context, intent|
  Log.v "WifiDetector", intent.getExtras.to_s
  toast intent.getExtras.to_s
  wifi_service = Context.getSystemService(Context::WIFI_SERVICE)
  wifi_info = wifi_service.connection_info
  if wifi_info
    toast "Connected to #{wifi_info.getBSSID}"
  else
    toast "Not connected to any WIFI network"
  end
end
```

* Rebuild and install the application
* You should now see a toast whenever the WIFI connection state changes.
  DOES NOT WORK, YET!
