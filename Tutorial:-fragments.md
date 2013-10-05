## Our goal  ***INCOMPLETE***

Use fragments in a Ruboto activity.

## Prerequisites

* You should have completed the [[Getting started with Ruboto]].
* Read about fragments in the Android developer docs:  http://developer.android.com/guide/components/fragments.html
* Have an emulator running or a device with USB debugging connected.

This tutorial has been tested with the following setups:

ruboto|RubotoCore| Device | Android|Android SDK| Tester |
------|----------|--------|--------|-----------|--------|
0.15.0|   0.5.6  |Emulator|  4.1.2 |   22.2.1  |[donv](https://github.com/donv)|


## Create your project

```
ruboto gen app --package org.ruboto.example.fragments
cd fragments
```

## Load the XML layout in the activity

Change the onCreate method in **src/fragments_activity.rb to this

```Ruby
def onCreate(savedInstanceState)
    super
    setContentView($package.R.layout.fragment_layout)
end
```

## Add the main activity layout XML

Add a new file **res/layout/fragment_layout.xml**

```XML
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="match_parent" android:layout_height="match_parent">

    <fragment class="com.example.android.apis.app.FragmentLayout$TitlesFragment"
            android:id="@+id/titles" android:layout_weight="1"
            android:layout_width="0px" android:layout_height="match_parent" />

    <FrameLayout android:id="@+id/details" android:layout_weight="1"
            android:layout_width="0px" android:layout_height="match_parent"
            android:background="?android:attr/detailsElementBackground" />

</LinearLayout>
```

## Add the fragment class file

Add a new file **src/example_fragment.rb``` with the following content:

```Ruby
class ExampleFragment < android.app.Fragment
  def onCreateView(inflater, container, savedInstanceState)
    # Inflate the layout for this fragment
    inflater.inflate($package.R.layout.example_fragment, container, false)
  end
end
```