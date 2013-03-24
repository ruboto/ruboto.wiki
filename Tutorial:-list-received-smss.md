## Goal

List stored SMS messages.

## Prerequisites

* You should have completed the [[Getting started with Ruboto]] tutorial.

This tutorial has been tested with the following setups

 Platform  |    JDK   |  ant  |   Ruby   |  ruboto   |RubotoCore| Device          | API level | Tester |
-----------|----------|-------|----------|-----------|----------|:---------------:|-----------|--------|
OS X 10.8.3| 1.7.0_15 | 1.8.4 |MRI 2.0.0 | 0.11.0.dev|  0.5.3   |Samsung Galaxy S3| android-15|[donv](https://github.com/donv)|

## Create the app, install, and run it

Connect your device.

```
ruboto gen app --package org.ruboto.example.sms_list
cd sms_list
rake update_scripts:restart
```

You should see the standard "What hath Matz wrought?" screen.

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)


## Change the layout

Edit **src/sms_list.rb** to this:

```Ruby
require 'ruboto/widget'

ruboto_import_widgets :LinearLayout, :ListView

class SmsListActivity
  def onCreate(bundle)
    super
    set_title 'Ruboto SMS List'

    self.content_view =
        linear_layout :orientation => :vertical do
          @list_view = list_view :list => [], :id => 42,
                                 :width => :match_parent, :gravity => :center
        end
  end

  def onResume
    cursor = content_resolver.query(java.net.Uri.parse('content://sms/inbox'), null, null, null, null)
    cursor.moveToFirst
    messages = []
    do{
   String msgData = "";
   for(int idx=0;idx<cursor.getColumnCount();idx++)
   {
       msgData += " " + cursor.getColumnName(idx) + ":" + cursor.getString(idx);
   }
}while(cursor.moveToNext());
  end
end
```


## Install the app

```bash
rake install start
```