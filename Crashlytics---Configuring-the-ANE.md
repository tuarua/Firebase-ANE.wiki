## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.CrashlyticsANE</extensionID>
    <extensionID>com.google.firebase.firebase-crashlytics</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update accordingly.

```xml
<manifest android:installLocation="auto">
    <provider 
        android:authorities="air.com.tuarua.firebaseane.example.crashlyticsinitprovider"
        android:name="com.crashlytics.android.CrashlyticsInitProvider"
        android:exported="false"
        android:initOrder="99" />
     <meta-data
        android:name="firebase_crashlytics_collection_enabled"
        android:value="false" />
    <activity android:name="com.tuarua.firebase.crashlytics.CrashlyticsActivity" />
    ...
</manifest>
```

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.CrashlyticsANE</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest.

```xml
<InfoAdditions>
    <![CDATA[
        <key>firebase_crashlytics_collection_enabled</key>
        <false/>
        ...
    ]]>
</InfoAdditions>
```
