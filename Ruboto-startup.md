Here is a description of the most typical startup use case for Ruboto:  Starting the initial Activity.  We will try to update this page as Ruboto and JRuby evolves.  If you see anything you can improve, please add your contribution.

* It all starts by Android forking the "Zygote" process and add the apk classes to the class path.
* Android reads the AndroidManifest and instantiates the Activity that is marked as the launcher activity:

```xml
        <activity android:label='@string/app_name' android:name='StartupTimerActivity'>
            <intent-filter>
                <action android:name='android.intent.action.MAIN'/>
                <category android:name='android.intent.category.LAUNCHER'/>
            </intent-filter>
        </activity>
```
