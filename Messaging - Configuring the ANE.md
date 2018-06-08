## Android

##### The ANE + Dependencies

As well as adding all the dependencies from Analytics the following are also required

````xml
<extensions>
    <extensionID>com.tuarua.firebase.MessagingANE</extensionID>
    <extensionID>com.google.firebase.firebase-messaging</extensionID>
    ...
</extensions>
`````

You will also need to include the following in your app manifest. Update **_air.com.yourcompany.appid_** with your application Id,
remembering to include the _**air.**_ prefix unless you are specifically removing it as part of your build options.

````xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
     <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
     <permission android:name="air.[your.app.id].permission.C2D_MESSAGE" android:protectionLevel="signature" />
     <uses-permission android:name="air.[your.app.id].permission.C2D_MESSAGE" />
    ...
    <application android:enabled="true">
        <service android:name="com.tuarua.firebase.messaging.MessagingService">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT"/>
            </intent-filter>
        </service>
        <service android:name="com.tuarua.firebase.messaging.InstanceIDService">
            <intent-filter>
                <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
            </intent-filter>
        </service>
    </application>
    
</manifest>
`````

-------------

## iOS

##### The ANE + Dependencies

N.B. You must use a Mac to build an iOS app using this ANE. Windows is NOT supported.

As well as adding all the dependencies from Analytics the following are also required

````xml
<extensions>
    <extensionID>com.tuarua.firebase.MessagingANE</extensionID>
    ...
</extensions>
`````

You will also need to include the following in your app manifest.

````xml
<InfoAdditions>
    <![CDATA[
        <key>UIBackgroundModes</key>
        <array>
            <string>remote-notification</string>
        </array>
        ...
    ]]>
</InfoAdditions>
`````
