##  Goal
Utilize the Android WebView component to display and interact with content.

## Prerequisites
You should have completed the [[Setting Up a Ruboto Development Environment]] tutorial.

## Android WebView docs
The Android developer documentation includes a useful guide to web apps and using WebView: http://developer.android.com/guide/webapps/index.html

WebView API reference: http://developer.android.com/reference/android/webkit/WebView.html

## Install API 19 
Since Android 4.4 KitKat (API 19), the WebView component has been based on the Chromium browser.

See: http://developer.android.com/guide/webapps/migrating.html

> This change upgrades WebView performance and standards support for HTML5, CSS3, and JavaScript to match the latest web browsers.

This tutorial is based upon API 19. Use the Android SDK manager to install API 19:
```
android sdk
```
Select ```SDK Platform``` under the ```Android 4.4.2 (API 19)``` branch and a system image if an emulator is desired. Install the packages.

## Ruboto version

This tutorial requires Ruboto version 1.3.0 or greater. Verify version:
```
ruboto --version
1.3.0
```
If necessary, download and install an up to date version of Ruboto.

## Create Ruboto App

Create a Ruboto project targeting API 19:
```
ruboto gen app --package=org.ruboto.webviewtutorial --target=19
```
Change into project diectory:
```
cd webviewtutorial
```
Install JRuby jars in project:
```
ruboto gen jruby 1.7.19
```
Compile and install default demo app, verify it runs. 

## Initial WebView App
Create or replace these files with these contents... 

### Layout
File ./res/layout/webviewtutorial.xml:
```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" >
    <WebView
      android:layout_width="match_parent"
      android:layout_height="match_parent"
      android:id="@+id/webview" />
</RelativeLayout>
```

### Assets
File ./assets/html/tutorial.html:
```html
<html>
  <head>
    <script src="../js/tutorial.js"></script>
  </head>
  <body>
    <h1>Webview Tutorial</h1>
    <div id="tutorial-images" ></div>
    <ul id='tutorial-list'> </ul>
  </body>
</html>
```
File ./assets/js/tutorial.js:
```javascript
// initially tutorial.js contains no code
```

### Activity
File ./src/webviewtutorial_activity.rb:
```ruby
require 'ruboto/widget'
require 'ruboto/util/toast'

class WebviewtutorialActivity

  def onCreate(bundle)
    super
    set_title 'Webview Tutorial'
    setup_webview
  end

  def on_create_options_menu menu
    super
    setup_menu menu
    true
  end

  def setup_webview
    android::webkit::WebView.web_contents_debugging_enabled = true
    self.content_view = Ruboto::R::layout::webviewtutorial
    @webview = self.find_view_by_id Ruboto::R::id::webview
    set = @webview.settings
    set.use_wide_view_port = true
    set.load_with_overview_mode = true
    set.java_script_enabled = true
    set.loads_images_automatically = true
    set.support_zoom = true            # enable zoom
    set.built_in_zoom_controls = true  # includes pinch gesture
    set.display_zoom_controls = false  # do not display +/- zoom controls
    @webview.load_url "file:///android_asset/html/tutorial.html"
  end

  def setup_menu menu
  end

end
```
###Build

To ensure changes to assets are included in package, clean old files before each build:
```shell
rake clean
rake debug
rake reinstall
rake log
``` 
When run the app should display a simple white page with the title "Webview Tutorial"

## Executing Javascript









