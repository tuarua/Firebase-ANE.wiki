## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

````xml
<extensions>
    <extensionID>com.tuarua.google.GoogleSignInANE</extensionID>
    <extensionID>android.arch.lifecycle.runtime</extensionID>
    <extensionID>com.google.android.gms.play-services-auth</extensionID>
    ...
</extensions>
`````

You will also need to include the following in your app manifest.

````xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
    ...
    <application android:enabled="true">
        <activity android:name="com.google.android.gms.auth.api.signin.internal.SignInHubActivity"
            android:screenOrientation="portrait"
            android:windowSoftInputMode="stateAlwaysHidden|adjustPan" />
        ...
    </application>
    
</manifest>
`````

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

````xml
<extensions>
    <extensionID>com.tuarua.google.GoogleSignInANE</extensionID>
    ...
</extensions>
`````

You will also need to package **GoogleSignIn.bundle** in the root when packaging your AIR app.
