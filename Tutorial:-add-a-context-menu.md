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

```ruby
def onCreateContextMenu(menu, v, menuInfo)
  super
  menu.header_title = 'Context Menu'
  menu.add(0, v.id, 0, 'Action 1')
  menu.add(0, v.id, 0, 'Action 2')
end
```

## Redeploy your app

```bash
rake install start
```

After your app restarts, you should be able to press the menu button to diaply a menu.  Selecting any of the menu items should pop up a toast with the title of the menu item.