## Android

##### The ANE + Dependencies

As well as adding all the dependencies from Analytics the following are also required

````xml
<extensions>
    <extensionID>com.google.firebase.firebase-auth</extensionID>
    <extensionID>com.tuarua.firebase.AuthANE</extensionID>
    ...
</extensions>
`````

You will also need to include the following in your app manifest. Update accordingly.

````xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
    ...
</manifest>
`````

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

As well as adding all the dependencies from Analytics the following are also required

````xml
<extensions>
    <extensionID>com.tuarua.firebase.AuthANE</extensionID>
    ...
</extensions>
`````
