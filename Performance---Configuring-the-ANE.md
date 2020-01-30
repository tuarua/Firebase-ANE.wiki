## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

Secondly, complete the _Configuring the ANE_ section for [Remote Config](https://github.com/tuarua/Firebase-ANE/wiki/Remote-Config---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.PerformanceANE</extensionID>
    <extensionID>com.google.firebase.firebase-perf</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update **_air.com.yourcompany.appid_** with your application Id,
remembering to include the _**air.**_ prefix unless you are specifically removing it as part of your build options.

```xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES" />
    <uses-permission android:name="com.google.android.providers.gsf.permission.WRITE_GSERVICES" />
    ...
    <application android:enabled="true">
    <provider
        android:name="com.google.firebase.perf.provider.FirebasePerfProvider"
        android:authorities="air.com.yourcompany.appid.firebaseperfprovider"
        android:exported="false"
        android:initOrder="101" />
    <service android:name="com.google.firebase.components.ComponentDiscoveryService" >
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.perf.FirebasePerfRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        ...
    </service>
    </application>
    
</manifest>
```

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

Secondly, complete the _Configuring the ANE_ section for [Remote Config](https://github.com/tuarua/Firebase-ANE/wiki/Remote-Config---Configuring-the-ANE).


```xml
<extensions>
    <extensionID>com.tuarua.firebase.PerformanceANE</extensionID>
    ...
</extensions>
```