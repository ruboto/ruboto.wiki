# Example: Greeting Card

*INCOMPLETE!*

## Our goal

Display a greeting card

## Prerequisites

* You should have completed the [[Getting started with Ruboto]] tutorial.
* A connected Android device or emulator.

This tutorial has been tested with the following setups

 Platform  |   JDK  |  ant  |  Ruby   | ruboto |ruboto-core| Device        | API level | Tester |
-----------|--------|-------|---------|--------|-----------|:-------------:|-----------|--------|
OS X 10.8.3|1.7.0_21| 1.8.4 |MRI 2.0.0| 0.12.0 |           | HTC Desire HD | android-10|[donv](https://github.com/donv)|

# Generate, install, and start your app

```
ruboto gen app --package org.ruboto.examples.ruboto_home_page
cd ruboto_home_page
rake install start
```

You should see an application called "Ruboto Home Page" in your application list on the device.
You should eventually get "What hath Matz wrought?" and a button.  Clicking the button displays a short notification (toast) "Flipped a bit via butterfly".

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)

# Display the web page when the app is started

Edit the file ```src/ruboto_home_page_activity.rb``` to this:

```Ruby
import "android.content.Intent"
import "android.net.Uri"

class RubotoHomePageActivity
  def on_create(bundle)
  end

  def on_resume
     intent = Intent.new(Intent::ACTION_VIEW)

    intent.setData(Uri.parse("http://ruboto.org/"))
    startActivity(intent)
    finish
  end
end
```

### Update and start the app

```
rake install start
```

After the app has started, it should display the Ruboto home page.

![Ruboto Home Page](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_ruboto_home_page.png)
