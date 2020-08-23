## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.squareup.okhttp3.okhttp</extensionID>
    <extensionID>com.google.guava.guava</extensionID>
    <extensionID>com.google.firebase.firebase-firestore-ktx</extensionID>
    <extensionID>com.tuarua.firebase.FirestoreANE</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update accordingly.

```xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    ...
    <application android:enabled="true">
        <service android:name="com.google.firebase.components.ComponentDiscoveryService" >
            <meta-data
                android:name="com.google.firebase.components:com.google.firebase.firestore.FirestoreRegistrar"
                android:value="com.google.firebase.components.ComponentRegistrar" />
            <meta-data
                android:name="com.google.firebase.components:com.google.firebase.firestore.ktx.FirebaseFirestoreKtxRegistrar"
                android:value="com.google.firebase.components.ComponentRegistrar" />
            ...
         </service>
    ...
    </application>
</manifest>
```

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.FirestoreANE</extensionID>
    ...
</extensions>
```

You will also need to package **gRPCCertificates.bundle** in the root when packaging your AIR app.

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/firestore-package.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/firestore-package.png)
