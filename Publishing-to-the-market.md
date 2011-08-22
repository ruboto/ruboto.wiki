Register as an Android developer at http://market.android.com/publish

Read and follow

* http://developer.android.com/guide/publishing/preparing.html
* http://developer.android.com/guide/publishing/app-signing.html
* http://developer.android.com/guide/publishing/publishing.html

## Generate a signing key

```
keytool -genkey -v -keystore ~/android_market.keystore -alias android_market -keyalg RSA -keysize 2048 -validity 10000
```

Edit **local.properties** and add properties for your keystone:

```
key.store=/home/uwe/android_market.keystore
key.alias=android_market
```

## Release

```
rake release
```
