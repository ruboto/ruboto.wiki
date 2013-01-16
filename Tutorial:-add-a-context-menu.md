## Goal

Add a menu to a newly generated app.

## Prerequisites

You should have completed the [[Getting started with Ruboto]] tutorial.  You can use an android device or the emulator to run your app.

This tutorial has been tested on the following configurations

|_.ruboto     |_.jruby-jars|_.Device         |_.api-level|
|    0.10.0   |    1.7.1   |Samsung Galaxy S3|     15    |
|    0.10.0   |    1.7.1   |Emulator         |     15    |
|    0.10.0   |    1.7.1   |Emulator         |     10    |

## Create the app and run it

```bash
ruboto gen app --package org.ruboto.examples.menu_example
cd menu_example
rake install start
```
You should now see the familiar "What hath Matz wrought?".

!https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png(A fresh app)!


## Add the menu

Add a callback for opening the menu.  Edit the *assets/scripts/menu_example_activity.rb*, and add the following method:

```Ruby
  def on_create_options_menu(menu)
    menu.add('Action 1').set_on_menu_item_click_listener do |menu_item|
      @text_view.text = menu_item_title
      toast menu_item.title
      true # Prevent other listeners from executing.
    end

    mi = menu.add('Action 2')
    mi.set_icon $package.R::drawable::get_ruboto_core
    mi.set_on_menu_item_click_listener do |menu_item|
      @text_view.text = menu_item.title
      toast menu_item.title
      true # Prevent other listeners from executing.
    end
    true # Display the menu.
  end
```

## Redeploy your app

```bash
rake install start
```

After your app restarts, you should be able to press the menu button to diaply a menu.  Selecting any of the menu items should pop up a toast with the title of the menu item.
