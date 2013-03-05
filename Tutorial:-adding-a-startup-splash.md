##  Goal

Display a splash screen when startup

## Prerequisites

You should have completed the [[Getting started with Ruboto]] tutorial.

This tutorial has been tested with the following setups

| Platform |   JDK   |Ruby|Ruboto|Ruboto Core| Device  |API level|Tester|
|----------|----------|----------|----------|----------|----------|----------|----------|
|ArchLinux x86_64|openjdk 7.u13_2.3.7-2| 1.9.3|0.10.1|  0.5.2   |Sony Xperia SL|   16 |[Nyangawa](https://github.com/Nyangawa)|


## Create the app and install it

Connect your device or start the emulator.

```
ruboto gen app --package org.ruboto.example.splash
cd splash
rake install start
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)

## Add a splash screen
Ruboto has a built in XML-based splash function. So you can directly use it by adding res/layout/splash.xml.
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:orientation="vertical"
    android:gravity="center_horizontal|center_vertical"
    android:background="#ffffff"
>
<ImageView
    android:layout_width="fill_parent" 
    android:layout_height="fill_parent"
    android:src="@drawable/ic_launcher"
    android:scaleType="fitCenter"
    android:layout_weight="1"
/>
  <TextView android:id="@+id/text"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Please wait..."
            android:color="#000000"
  />
</LinearLayout>

```
And we have a default splash image res/drawable-(h,m,l)dpi/ic_launcher.png. You can replace it if you want.

## Try it!

Redeploy the application with new scripts

```
rake install start
```

You should now be able to meet a splash screen before you see our standard "What hath Matz wrought?" screen.

Enjoy!