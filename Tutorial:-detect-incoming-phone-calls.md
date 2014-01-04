## Our goal

We want to detect incoming phone calls, and display a toast with the incoming phone number.

We will be using a BroadcastReceiver registered in the AndroidManifest.xml

## Prerequisites

* You should have completed the [[Getting started with Ruboto]].

This tutorial has been tested with the following setups:

|ruboto|RubotoCore| Device  | Android|Android SDK| Tester                        |
|------|----------|---------|--------|-----------|-------------------------------|
| 1.0.0|   0.5.6  |Emulator |  4.1.2 |    22.3   |[donv](https://github.com/donv)|


## Setup environment

Our app will use Android 4.1, api level 16.

```
ruboto setup -y -t 16
```

## Create your project

```
ruboto gen app -t 16 --package org.ruboto.example.call_detector
cd call_detector
```

## Add the BroadcastReceiver to your project

```bash
ruboto gen class BroadcastReceiver --name PhoneStateReceiver
```

## A toast!

Edit *src/phone_state_receiver.rb* to this:

```ruby
require 'ruboto/broadcast_receiver'
require 'ruboto/util/toast'

import android.telephony.TelephonyManager
import android.util.Log

class PhoneStateReceiver
  def onReceive(context, intent)
    state = intent.getStringExtra(TelephonyManager::EXTRA_STATE)
    number = intent.getStringExtra(TelephonyManager::EXTRA_INCOMING_NUMBER)
    Log.i 'CallDetector', "PhoneStateReceiver called: #{state} #{number}"
    context.toast "Phone state: #{state} #{number}"
  end
end
```

## Add intent filter and permission declaration to the manifest

Edit **AndroidManifest.xml**.

Add this intent filter to the ```receiver``` tag for PhoneStateReceiver:
```xml
<receiver android:name=".PhoneStateReceiver">
    <intent-filter>
        <action android:name="android.intent.action.PHONE_STATE" />
    </intent-filter>
</receiver>
```

Add this permission declaration just below the ```uses-sdk```tag:

```xml
<uses-permission android:name='android.permission.READ_PHONE_STATE'/>
```

## Go!

Install the application:

```
ruboto emulator
rake install
```

## Simulate the call

```bash
telnet localhost 5554
```

```
gsm call 5554242
```

You should see an incoming call in your emulator, and a toast with the state and the number

    "Phone state: RINGING 5554242".

Enjoy!