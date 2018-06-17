## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

````xml
<extensions>
    <extensionID>com.tuarua.firebase.StorageANE</extensionID>
    <extensionID>com.google.firebase.firebase-storage</extensionID>
    ...
</extensions>
`````

You will also need to include the following in your app manifest. Update accordingly.

````xml
<manifest android:installLocation="auto">
   <uses-permission android:name="android.permission.INTERNET"/>
   <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
   <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
   ...
</manifest>
`````

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

````xml
<extensions>
    <extensionID>com.tuarua.firebase.StorageANE</extensionID>
    ...
</extensions>
`````
