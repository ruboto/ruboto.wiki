##  Goal

Display a splash screen when startup

## Prerequisites

You should have completed the [[Getting started with Ruboto]] tutorial.

This tutorial has been tested with the following setups

| Platform |   JDK   |Ruby|Ruboto|Ruboto Core| Device  |API level|Tester|
|----------|----------|----------|----------|----------|----------|----------|----------|
|ArchLinux|openjdk 7.u13_2.3.7-2| 1.9.3|0.10.1|  0.5.2   |Sony Xperia SL|   16 |[Nyangawa](https://github.com/Nyangawa)|


## Create the app and install it

Connect your device or start the emulator.

```
ruboto gen app --package org.ruboto.example.splash
cd splash
rake install start
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)


## Generate our main activity after splash
```
ruboto gen class Activity --name=ButterflyActivity
```

Edit *src/splash_activity.rb* to this:

```ruby
require 'ruboto/widget'

ruboto_import_widgets :ImageView, :LinearLayout

class SplashActivity
  def on_create(bundle)
    super
    self.content_view =
      linear_layout :orientation => :vertical do
      image_view :image_resource => $package.R.drawable.splash, 
                 :layout         => {:weight= => 1, :height= => :fill_parent, :width= => :fill_parent}
    end
    splashActivity = self
    Thread.new do 
      sleep 5
      intent = Intent.new(self, $package.ButterflyActivity.java_class);
      startActivity(intent);
      splashActivity.finish
    end
  end
end

```
So that our splash will last for 5 seconds. And please don't forget to put a splash image in *res/drawable/* and rename it as *splash.png*

## Set splash to fullscreen

Edit *AndroidManifest.xml*:

```xml
<activity android:label='@string/app_name' android:name='SplashActivity' android:theme="@android:style/Theme.NoTitleBar.Fullscreen">

```
Add *android:theme="@android:style/Theme.NoTitleBar.Fullscreen* in your SplashActivity, now it will be fullscreen.

## Try it!

Redeploy the application with new scripts

```
rake install start
```

You should now be able to meet a splash screen before you see our standard "What hath Matz wrought?" screen.

Enjoy!