## Our goal

Run A Simple Ruboto App without having to install Ruboto-Core.apk or Include the Core code in the project.

## Prerequisites

* You should have completed the [[Getting started with Ruboto]] tutorial.
* A connected Android device or emulator with phone capability.

This tutorial has been tested with the following setups

 Platform  |    JDK   |  ant  |   Ruby   |  ruboto  | jruby-jars | Device        | API level | Tester |
-----------|----------|-------|----------|----------|------------|:-------------:|-----------|--------|
 windows 7 | 1.6.0_33 | 1.8.2 |MRI 1.8.7 |   0.8.0  |            |   Mi2s        | android-18|[yizhi401]


# Generate, install, and start your app

```
ruboto gen app --package org.ruboto.examples.ruboto_phone_home
cd ruboto_phone_home
rake install start
```

You should see an application called "Run Without Core Install" in your application list on the device.
If you launch your app now with Ruboto-Core installed, You should get "What hath Matz wrought?" and a button.  Clicking the button displays a short notification (toast) "Flipped a bit via butterfly".

![A fresh app](https://github.com/ruboto/ruboto/raw/master/examples/screen_shot_fresh_app.png)

But if you haven't install the core, you should get a page asking you to download the Ruboto Core in the market.
So this is our goal, if you have installed the Ruboto-Core.apk, just uninstall it, and make your app looks like the first time you boot a Ruboto application.

# Get the Ruboto-Core.apk

Ruboto Core must be used when running the Ruboto app, but not everyone want to install one more app just to use the Ruboto application.  So my solution is to put Ruboto-Core.apk in the SDcard, and load it dynamically at runtime.

You can get the ruboto-core.apk from the market, 
or build it from source (see:https://github.com/ruboto/ruboto-core)
or find it in the /data/app/ directory if you have a root phone and have installed the Ruboto Core platform.

Once you get the Ruboto Core .apk file, rename it to RubotoCore.apk and put it into the SDcard's root directory.  We use this name and directory for the current demo.

# Tell your application to find the apk and load it.

Edit the file ```src/org/ruboto/JRubyAdapter.java``` to this:

    import dalvik.system.DexClassLoader;

    @SuppressWarnings({ "unchecked", "rawtypes" })
    public static synchronized boolean setUpJRuby(Context appContext, PrintStream out) {
          //......omitted the unchanged code....
          //around line 161
    			try {
				scriptingContainerClass = Class
						.forName("org.jruby.embed.ScriptingContainer");
				System.out.println("Found JRuby in this APK");
				classLoader = JRubyAdapter.class.getClassLoader();
				try {
					apkName = appContext.getPackageManager()
							.getApplicationInfo(appContext.getPackageName(), 0).sourceDir;
				} catch (NameNotFoundException e) {
				}
			} catch (ClassNotFoundException e1) {
				String packageName = "org.ruboto.core";
				try {
					PackageInfo pkgInfo = appContext.getPackageManager()
							.getPackageInfo(packageName, 0);
					apkName = pkgInfo.applicationInfo.sourceDir;
					RUBOTO_CORE_VERSION_NAME = pkgInfo.versionName;
					System.out.println("Found JRuby in platform APK");
					classLoader = new PathClassLoader(apkName,
							JRubyAdapter.class.getClassLoader());

				} catch (PackageManager.NameNotFoundException e2) {
					System.out.println("JRuby not found in local APK:");
					e1.printStackTrace();
					System.out.println("JRuby not found in platform APK:");
					e2.printStackTrace();
					try {
						String libPath = Environment
								.getExternalStorageDirectory()
								+ "/RubotoCore.apk";
						File tmpDir = appContext.getDir("dex", 0);
						classLoader = new DexClassLoader(libPath,
								tmpDir.getAbsolutePath(), null,
								JRubyAdapter.class.getClassLoader());

						apkName = Environment.getExternalStorageDirectory()
								+ "/RubotoCore.apk";
						RUBOTO_CORE_VERSION_NAME = "0.6.0";
					} catch (Exception e3) {
						android.util.Log.i("mInfo",
								"JRuby not found in SDcard:");
						e3.printStackTrace();
						return false;
					}
				}

				try {
					scriptingContainerClass = Class.forName(
							"org.jruby.embed.ScriptingContainer", true,
							classLoader);
				} catch (ClassNotFoundException e) {
					// FIXME(uwe): ScriptingContainer not found in the platform
					// APK...
					e.printStackTrace();
					return false;
				}
			}
           //......omitted the unchanged code
    }

Remember to import the DexClassLoader!

### Rebuild the application and install

Rebuild the application:
```
rake
```

Then goto the /bin directory and install the new .apk file.

Note: I tried to use "rake reinstall" but failed, maybe you can try to reinstall using the command-line.

After the app has started, you can see the same page like the Ruboto Core is installed. But this time, we didn't install it, but only put the Ruboto Core .apk file in the SDcard.

## Update ** a much simpler solution !

For the latest Ruboto version, simply:

in your prompt:
```ruby 
gem install jruby-jars
```

followed by
```ruby 
ruboto gen jruby  # in the app directory
```
And as you go on developing, keep using
```ruby 
rake install start
```
as you normally would.

Enjoy :)
