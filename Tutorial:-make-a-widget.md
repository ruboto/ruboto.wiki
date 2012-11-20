## <font color="red">IN PROGRESS!</font>


## Goal

Make a widget that can be placed on the home screen.  The widget should display some current information and respond to user interaction.

## Prerequisites

* You should have completed the [[Getting started with Ruboto]] tutorial.
* You should have read http://developer.android.com/guide/practices/ui_guidelines/widget_design.html
* You should have read http://developer.android.com/guide/topics/appwidgets/index.html
* You should have read http://developer.android.com/design/patterns/widgets.html

This tutorial has been tested with the following setups

 Platform  |    JDK   |  ant  |   Ruby   |  ruboto  |RubotoCore| Device          | API level | Tester |
-----------|----------|-------|----------|----------|----------|:---------------:|-----------|--------|
OS X 10.8.2| 1.7.0_09 | 1.8.2 |MRI 1.8.7 |0.10.0.dev|  0.4.7   |Samsung Galaxy S3| android-15|[donv](https://github.com/donv)|

## Create the app, install, and run it

Connect your device.

http://developer.android.com/shareables/app_widget_templates-v4.0.zip

```
ruboto gen app --package org.ruboto.example.widget
cd widget
rake update_scripts:restart
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)

## Download the App Widgets Templates Pack for Android 4.0

http://developer.android.com/shareables/app_widget_templates-v4.0.zip

## Declare your widget in the manifest

Add the following lines to your *AndroidManifest.xml* file, and the end of the ```application``` tag:

```
<receiver android:name="ExampleAppWidgetProvider" >
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data android:name="android.appwidget.provider"
               android:resource="@xml/example_appwidget_info" />
</receiver>
```

## Add the widget layout

```xml
<FrameLayout
  android:layout_width="match_parent"
  android:layout_height="match_parent"
  android:padding="@dimen/widget_margin">

  <LinearLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal"
    android:background="@drawable/my_widget_background">
    …
  </LinearLayout>

</FrameLayout>
```


## Add the widget info

*res/xml/example_appwidget_info.xml*

```xml
<appwidget-provider xmlns:android="http://schemas.android.com/apk/res/android"
    android:minWidth="294dp"
    android:minHeight="72dp"
    android:updatePeriodMillis="86400000"
    android:previewImage="@drawable/preview"
    android:initialLayout="@layout/example_appwidget"
    android:configure="com.example.android.ExampleAppWidgetConfigure" 
    android:resizeMode="horizontal|vertical"
    android:widgetCategory="home_screen|keyguard"
    android:initialKeyguardLayout="@layout/example_keyguard">
    android:configure="org.ruboto.example.widget.ExampleAppWidgetConfigure" 
</appwidget-provider>
```



## Add the widget provider

Add a new file *src/org/ruboto/example/widget/ExampleAppWidgetProvider.java*:

```Java
public class ExampleAppWidgetProvider extends AppWidgetProvider {

    public void onUpdate(Context context, AppWidgetManager appWidgetManager, int[] appWidgetIds) {
        final int N = appWidgetIds.length;

        // Perform this loop procedure for each App Widget that belongs to this provider
        for (int i=0; i<N; i++) {
            int appWidgetId = appWidgetIds[i];

            // Create an Intent to launch ExampleActivity
            Intent intent = new Intent(context, ExampleActivity.class);
            PendingIntent pendingIntent = PendingIntent.getActivity(context, 0, intent, 0);

            // Get the layout for the App Widget and attach an on-click listener
            // to the button
            RemoteViews views = new RemoteViews(context.getPackageName(), R.layout.appwidget_provider_layout);
            views.setOnClickPendingIntent(R.id.button, pendingIntent);

            // Tell the AppWidgetManager to perform an update on the current app widget
            appWidgetManager.updateAppWidget(appWidgetId, views);
        }
    }
}
```

## Declare the configuration activity

```xml
<activity android:name=".ExampleAppWidgetConfigure">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_CONFIGURE"/>
    </intent-filter>
</activity>
```