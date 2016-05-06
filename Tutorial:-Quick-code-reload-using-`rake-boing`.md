## Goal

Get **REALLY** fast development cycles using the `Ruboto::Activity::Reload` module and `rake boing`.

## Prerequisites

You should have completed the [[Setting-Up-a-Ruboto-Development-Environment]] tutorial.

This tutorial has been tested with the following setups

| Platform   |  JDK   |Ruby|Ruboto|Ruboto Core|Device  |API level|       Tester                  |
| ---------- | ------ |----|------|-----------|--------|---------|-------------------------------|
|OS X 10.10.5|1.8.0_92| MRI|1.4.1 |   1.0.5   |Emulator|   16    |[donv](https://github.com/donv)|



## Create the app and install it

Connect your device or start the emulator.

```
ruboto gen app --package org.ruboto.activity_reload
cd activity_reload
ruboto emulator
rake install start
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)

## Add the `Ruboto::Activity::Reload` module to the initial activity `src/activity_reload_activity.rb`:

```ruby
require 'ruboto/widget'
require 'ruboto/util/toast'
require 'ruboto/activity/reload'   # <=== Add this line!

ruboto_import_widgets :Button, :LinearLayout, :TextView

# http://xkcd.com/378/

class ActivityReloadActivity
  include Ruboto::Activity::Reload   # <=== And this one!

  def onCreate(bundle)
    super
    set_title 'Domo arigato, Mr Ruboto!'

    self.content_view =
        linear_layout :orientation => :vertical do
          @text_view = text_view :text => 'What hath Matz wrought?', :id => 42, 
                                 :layout => {:width => :match_parent},
                                 :gravity => :center, :text_size => 48.0
          button :text => 'M-x butterfly', 
                 :layout => {:width => :match_parent},
                 :id => 43, :on_click_listener => proc { butterfly }
        end
  rescue Exception
    puts "Exception creating activity: #{$!}"
    puts $!.backtrace.join("\n")
  end

  private

  def butterfly
    @text_view.text = 'What hath Matz wrought!'
    toast 'Flipped a bit via butterfly'
  end

end
```

## Restart the app

    rake install start

## Do a quick change to the app

Edit `src/activitiy_reload_activity.rb:

```ruby
require 'ruboto/widget'
require 'ruboto/util/toast'
require 'ruboto/activity/reload'

ruboto_import_widgets :Button, :LinearLayout, :TextView

class ActivityReloadActivity
  include Ruboto::Activity::Reload
  
  def onCreate(bundle)
    super
    set_title 'Wow!  Quick code reload!'

    self.content_view =
        linear_layout :orientation => :vertical do
          @text_view = text_view :text => 'Now you see me!', :id => 42,
                                 :layout => {:width => :match_parent},
                                 :gravity => :center, :text_size => 48.0
          button :text => 'Transform',
                 :layout => {:width => :match_parent},
                 :id => 43, :on_click_listener => proc { transform }
        end
  rescue Exception
    puts "Exception creating activity: #{$!}"
    puts $!.backtrace.join("\n")
  end

  private

  def transform
    @text_view.text = "Now you don't!"
    toast 'Fastest code reload on Android!'
  end
end
```

## Try it!

    rake boing

The code changes are loaded directly, and the activity is restarted.

Enjoy!