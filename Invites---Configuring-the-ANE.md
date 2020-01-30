###  Firebase Invites is deprecated. You can create cross-platform invitation links that survive app installation using Firebase Dynamic Links. 

## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ sections for both [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE) 
and [DynamicLinks](https://github.com/tuarua/Firebase-ANE/wiki/Dynamic-Links---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.InvitesANE</extensionID>
    <extensionID>com.tuarua.google.GoogleSignInANE</extensionID>
    <extensionID>android.arch.lifecycle.runtime</extensionID>
    <extensionID>com.google.android.gms.play-services-auth</extensionID>
    <extensionID>com.google.firebase.firebase-invites</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update **_yourcompany.com_** with your domain.

```xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />
    <uses-permission android:name="android.permission.USE_CREDENTIALS" />
    ...
    <application android:enabled="true">
        ...
        <activity android:name="com.google.android.gms.auth.api.signin.internal.SignInHubActivity"
            android:screenOrientation="portrait"
            android:windowSoftInputMode="stateAlwaysHidden|adjustPan" />
        ...
    </application>
    
</manifest>
```

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

Firstly, complete the _Configuring the ANE_ sections for both [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE) 
and [DynamicLinks](https://github.com/tuarua/Firebase-ANE/wiki/Dynamic-Links---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.InvitesANE</extensionID>
    <extensionID>com.tuarua.google.GoogleSignInANE</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest.

```xml
<InfoAdditions>
    <![CDATA[
        <key>NSContactsUsageDescription</key>
        <string>MyExampleApp uses your contacts to make it easy to share recipes with your friends.</string>
        ...

    ]]>
</InfoAdditions>
```

You will also need to package **GoogleSignIn.bundle**, **GINInviteResources.bundle**, **GPPACLPickerResources.bundle** in 
the root when packaging your AIR app.

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/invites-package.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/invites-package.png)
