Here is a description of the most typical startup use case for Ruboto:  Starting the initial Activity.  We will try to update this page as Ruboto and JRuby evolves.  If you see anything you can improve, please add your contribution.

We will use the **Ruboto Benchmark Client** as an example:  https://github.com/ruboto/ruboto_benchmark_client

* It all starts by Android forking the "Zygote" process and adding the apk classes to the class path.
* Android reads the **AndroidManifest.xml** file and loads the Activity class that is marked as the **launcher activity**:
```xml
        <activity android:label='@string/app_name' android:name='StartupTimerActivity'>
            <intent-filter>
                <action android:name='android.intent.action.MAIN'/>
                <category android:name='android.intent.category.LAUNCHER'/>
            </intent-filter>
        </activity>
```
* At this time the class initialization code of the Activity class and its super classes is run.  In the benchmark app, this is when we start measuring the total startup time.
```Java
package org.ruboto.benchmarks;

public class StartupTimerActivity extends org.ruboto.EntryPointActivity {
    public static final long START = System.currentTimeMillis();
    public static long jrubyStart;
    public static long jrubyLoaded;
    public static long fireRubotoActivity;
    public static long scriptLoaded;
    public static Long stop;
    public static long platformInstallationStart;
    public static long platformInstallationDone;
}
```
```Java
package org.ruboto;

public class EntryPointActivity extends org.ruboto.RubotoActivity {
    private static final int INSTALL_REQUEST_CODE = 4242;
...
    private static final String RUBOTO_APK = "RubotoCore-release.apk";
    private static final String RUBOTO_URL = "http://ruboto.org/downloads/" + RUBOTO_APK;
}
```
```Java

package org.ruboto;

public class RubotoActivity extends android.app.Activity implements org.ruboto.RubotoComponent {
    public static final String THEME_KEY = "RUBOTO_THEME";
...
}
```

* After the class has been loaded and initialised, it is instantiated.  At this time the **object initialization** code is run.
```Java
package org.ruboto.benchmarks;

public class StartupTimerActivity extends org.ruboto.EntryPointActivity {
}
```
```Java
package org.ruboto;

public class EntryPointActivity extends org.ruboto.RubotoActivity {
    private int splash = 0;
    private ProgressDialog loadingDialog;
    private boolean dialogCancelled = false;
    private BroadcastReceiver receiver;
    private long enqueue;
    java.io.File localFile;
    protected boolean appStarted = false;
...
}
```Java
package org.ruboto;

public class RubotoActivity extends android.app.Activity implements org.ruboto.RubotoComponent {
    private final ScriptInfo scriptInfo = new ScriptInfo();
    private String remoteVariable = null;
    Bundle[] args;
```

