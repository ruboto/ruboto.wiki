##  Goal
Utilize the Android WebView component to display and interact with content.

## Prerequisites
You should have completed the [[Setting Up a Ruboto Development Environment]] tutorial.

## Android WebView docs
The Android developer documentation includes a useful guide to web apps and using WebView: http://developer.android.com/guide/webapps/index.html

WebView API reference: http://developer.android.com/reference/android/webkit/WebView.html

## Install API 19 
Since Android 4.4 KitKat (API 19), the WebView component has been based on the Chromium browser.

See: http://developer.android.com/guide/webapps/migrating.html

> This change upgrades WebView performance and standards support for HTML5, CSS3, and JavaScript to match the latest web browsers.

This tutorial is based upon API 19. Use the Android SDK manager to install API 19:
```
android sdk
```
Select ```SDK Platform``` under the ```Android 4.4.2 (API 19)``` branch and a system image if an emulator is desired. Install the packages.

## Ruboto version

This tutorial requires Ruboto version 1.3.0 or greater. Verify version:
```
ruboto --version
1.3.0
```
If necessary, download and install an up to date version of Ruboto.

## Create Ruboto App

Create a Ruboto project targeting API 19:
```
ruboto gen app --package=org.ruboto.webviewtutorial --target=19
```
Change into project diectory:
```
cd webviewtutorial
```
Install JRuby jars in project:
```
ruboto gen jruby 1.7.19
```
Compile and install default demo app, verify it runs. 



