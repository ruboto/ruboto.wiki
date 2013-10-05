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
