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

## Create Ruboto app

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

## Initial WebView app
Create or replace these files with contents... 

### Files
Layout file ./res/layout/webviewtutorial.xml:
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
Asset file ./assets/html/tutorial.html:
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
Asset file ./assets/js/tutorial.js:
```javascript
// initially tutorial.js contains no code
```
Activity file ./src/webviewtutorial_activity.rb:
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
### Build & run
To ensure changes to assets are included in package, clean old files before each build:
```shell
rake clean debug reinstall log
``` 
When run the app should display a simple white page with the title "Webview Tutorial"

## Evaluate javascript
To evaluate javascript in the WebView from the activity...

Add function ```add_item()``` to file ./assets/js/tutorial.js:
```javascript
function add_item(text) {
  var content = document.createTextNode(text); 
  var item = document.createElement('li')
  var list = document.getElementById('tutorial-list')
  item.appendChild(content)
  list.appendChild(item)
  return list.childElementCount
}
```
Add to method ```setup_menu``` in file ./src/webviewtutorial_activity.rb:
```ruby
menu.add( 'Add item' ).set_on_menu_item_click_listener proc { |item| eval_js_add_item ; true } 
```
Add method ```eval_js_add_item``` to class ```WebviewtutorialActivity``` in file ./src/webviewtutorial_activity.rb:
```ruby
def eval_js_add_item
  @webview.evaluate_javascript "add_item('#{Time.now}')", nil
end
```
### Build & run
```shell
rake clean debug reinstall log
``` 
Menu action 'Add Item' adds an item to a list in the webview when chosen.

## Evaluate synchronous javascript and return value
To evaluate synchronous javascript in the webview from the activity and return the result to the activity...

Add to method ```setup_menu``` in file ./src/webviewtutorial_activity.rb:
```ruby
menu.add( 'Add item return count'  ).set_on_menu_item_click_listener proc { |item| eval_js_add_item_return_count ; true } 
```
Add method ```eval_js_add_item_return_count``` to class ```WebviewtutorialActivity``` in file ./src/webviewtutorial_activity.rb:
```ruby
def eval_js_add_item_return_count
  @webview.evaluate_javascript "add_item('#{Time.now}')", Jscallback.new( self )
end
```
Add ```require``` to beginning of file ./src/webviewtutorial_activity.rb: 
```ruby
require_relative 'jscallback.rb'
```
Create file ./src/jscallback.rb:
```ruby
require 'json'

class Jscallback

  def initialize context
    @context = context
  end

  def onReceiveValue json
    android::util::Log.i "Webviewtutorial", "Jscallback#onReceiveValue: #{json}"
    value = JSON.load( json, nil, symbolize_names: true )
    @context.toast "Received value: #{value.inspect}"
  end

end
```
### Build & run
```shell
rake clean debug reinstall log
``` 
Menu action 'Add item return count' adds an item to a list in the webview and displays a toast containing the number of items in the list.

## Evaluate asynchronous javascript and return value
To evaluate asynchronous javascript in the webview from the activity and return the result to the activity...

Add functions ```load_image_return_size()``` and ```remove_image()``` to file ./assets/js/tutorial.js:
```javascript
function load_image_return_size() {
  var image = document.createElement('img')
  var images = document.getElementById( 'tutorial-images' )
  images.appendChild(image)
  image.src = 'file:///android_res/drawable/get_ruboto_core.png'
  return { 'width': image.width, 'height': image.height }
}
```
Add to method ```setup_menu``` in file ./src/webviewtutorial_activity.rb:
```ruby
menu.add( 'Load image return size' ).set_on_menu_item_click_listener proc { |item| eval_js_load_image_return_size ; true } 
```
Add method ```eval_js_load_image_return_size``` to class ```WebviewtutorialActivity``` in file ./src/webviewtutorial_activity.rb:
```ruby
def eval_js_load_image_return_size
  # ensure this doesn't accidentally work if image loaded from cache wins race
  @webview.clear_cache true    
  @webview.evaluate_javascript "load_image_return_size()", Jscallback.new( self ) 
end
```
### Build & run
```shell
rake clean debug reinstall log
``` 
Menu action 'Load image return size' adds an image to the page and displays a toast containing the dimensions of the image... except it doesn't work!

The image loads but the returned dimensions are zero (0). This happens because images are loaded asynchronously and the Javascript function returns before the image has finished loading.

It is tempting to try the quick fix of a short delay before returning, but this approach is detrimental to Javascript application and browser performance and degrades the user's experience. A better solution will be presented later...

## Executing Ruby in the activity from the webview
...more to come...
    