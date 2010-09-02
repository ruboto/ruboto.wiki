Solutions to common problems

## I do something that tries to communicate to a device (either a phone or an emulator) and get "error: device offine" or "waiting for device"

The anrdoid SDK (in particular, [adb](http://developer.android.com/guide/developing/tools/adb.html) sometimes has some issues, especially when you restart emulators. Running 

    $ adb kill-server; adb start-server

at a shell should fix it. You may have to try the command you want to run 2 or 3 times, especially if you're impatient, because the first one will make the server start again, but it may not finish in time for the first command to work. 

## I tried to install an apk on my device using adb and got `Failure [INSTALL_FAILED_DEXOPT]`

 The app probably doesn’t have enough space to install. See [this](http://www.androidjavadoc.com/1.0_r1/android/content/pm/PackageManager.html#INSTALL_FAILED_DEXOPT) for details. Delete some stuff, uninstall other apps, etc. If it's an emulator, sometimes the easiest approach is to just delete it and build a fresh emulator image. 


