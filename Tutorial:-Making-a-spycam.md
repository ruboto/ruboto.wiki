h2. Goal

Start a webserver that serves a fresh picture taken by the on board camera on each request.

h2. Prerequisites

You should have completed the [[Tutorial: Getting started with Ruboto]] tutorial.

This tutorial has been tested with the following setups

|_.Platform|_.  JDK   |_.Ruby|_.jruby-jars|_.ruboto |_.   Device    |_.API level|
|  OS X    | 1.6.0_24 |  MRI |    1.6.1   |  0.1.1  | HTC Desire HD |>.    10   |

h2. Create the app and install it

Connect your device.

```
ruboto gen app --package org.ruboto.example.spycam
cd spycam
rake install:restart
```

You should see the standard "What hath Matz wrought?" screen.

!https://github.com/ruboto/ruboto-core/raw/master/examples/screen_shot_fresh_app.png(A fresh app)!


h2. Install Bundler if it is not already present

```
gem install bundler
```

h2. Generate the bundler environment

```
bundle init
```

h2. Add the json gem to your environment

Edit *Gemfile* to this:

```ruby
source "http://rubygems.org"
gem 'json'
```

h2. Use the gem to encode and decode JSON strings

Edit *assets/scripts/using_bundler_activity.rb* to this:

```ruby
require 'ruboto'
require 'json'

ruboto_import_widgets :Button, :EditText, :LinearLayout, :TextView

$activity.handle_create do |bundle|
  setTitle 'Ruboto Bundler Example'

  setup_content do
    linear_layout :orientation => :vertical do
      text_view :text => 'Ruby structure:'
      edit_text :text => '[{:a => 1}]', :id => 42
      button :text => 'Encode', :id => 43
      text_view :text => 'JSON string:'
      edit_text :id => 44
      button :text => 'Decode', :id => 45
      text_view :text => 'Decoded:'
      edit_text :id => 46
    end
  end

  handle_click do |view|
    case view.id
    when 43
      find_view_by_id(44).text = JSON.generate(eval(find_view_by_id(42).text.to_s))
    when 45
      find_view_by_id(46).text = JSON.parse(find_view_by_id(44).text.to_s).inspect
    end
  end
end
```

h2. Try it!

Redeploy the application with new scripts

```
rake update_scripts:restart
```

You should now be able to encode Ruby data structures to JSON when you click the "Encode" button, and decode JSON strings to Ruby structures when you click the "Decode" button.

Enjoy!
