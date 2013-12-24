## Our goal

We want to scan barcodes and display their content.

We will be using ZXing:

* http://code.google.com/p/zxing/
* http://code.google.com/p/android-zxinglib/

## Prerequisites

* You should have completed the [[Getting started with Ruboto]].
* You need a device with camera connected with USB debugging.
* Internet access to download the jar.

This tutorial has been tested with the following setups:

  ruboto  |RubotoCore| ZXing | Device              | Android|Android SDK| Tester                        |
----------|----------|-------|---------------------|--------|-----------|-------------------------------|
   1.0.0  |   0.5.6  | 2.3.0 |Samsung Galaxy S3    |  4.1.2 |    22.3   |[donv](https://github.com/donv)|


## Setup environment

```
ruboto setup -t 15
```

## Create your project

```
ruboto gen app -t 15 --package org.ruboto.example.barcode_scanning
cd barcode_scanning
```

## Add the ZXing core jar to your project

Download https://android-zxinglib.googlecode.com/files/android-zxinglib-1.0.zip, unpack it and copy ```android-zxinglib-1.0/ZXingLib/libs/core.jar``` to the ```libs``` directory in your project.



## Go!

Update the scripts and restart the application:

```
rake update_scripts:restart
```

You should see a progress dialog and then a button that will start the barcode scanning.

Enjoy!
