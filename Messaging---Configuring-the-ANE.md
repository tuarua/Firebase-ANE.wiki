## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.MessagingANE</extensionID>
    <extensionID>com.google.firebase.firebase-messaging</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update **_air.com.yourcompany.appid_** with your application Id,
remembering to include the _**air.**_ prefix unless you are specifically removing it as part of your build options.

```xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
     <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
     <permission android:name="air.[your.app.id].permission.C2D_MESSAGE" android:protectionLevel="signature" />
     <uses-permission android:name="air.[your.app.id].permission.C2D_MESSAGE" />
    ...
    <application android:enabled="true">
        <service android:name="com.google.firebase.components.ComponentDiscoveryService" >
        ...
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.messaging.FirebaseMessagingRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.datatransport.TransportRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.installations.FirebaseInstallationsRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        ...
        </service>
        <service android:name="com.tuarua.firebase.messaging.MessagingService">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT"/>
            </intent-filter>
        </service>
        <service
            android:name="com.google.android.datatransport.runtime.backends.TransportBackendDiscovery">
            <meta-data
                android:name="backend:com.google.android.datatransport.cct.CctBackendFactory"
                android:value="cct" />
        </service>
        <service
            android:name="com.google.android.datatransport.runtime.scheduling.jobscheduling.JobInfoSchedulerService"
            android:exported="false"
            android:permission="android.permission.BIND_JOB_SERVICE" >
        </service>
        <receiver
            android:name="com.google.android.datatransport.runtime.scheduling.jobscheduling.AlarmManagerSchedulerBroadcastReceiver"
            android:exported="false" />
    </application>
    
</manifest>
```

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

As well as adding all the dependencies from Analytics the following are also required

```xml
<extensions>
    <extensionID>com.tuarua.firebase.MessagingANE</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest.

```xml
<InfoAdditions>
    <![CDATA[
        <key>UIBackgroundModes</key>
        <array>
            <string>remote-notification</string>
        </array>
        ...
    ]]>
</InfoAdditions>
```

Update **_XXXXXXXX_** with your Apple team identifier    
Update **_com.yourcompany.appid_** with your application Id

```xml
<Entitlements>
<![CDATA[
    <key>keychain-access-groups</key>
    <array>
        <string>XXXXXXXX.*</string>
    </array>
    <key>get-task-allow</key>
    <true/> // set to true for DEVELOPMENT ONLY
    <key>application-identifier</key>
    <string>XXXXXXXX.com.yourcompany.appid</string>
    <key>com.apple.developer.team-identifier</key>
    <string>XXXXXXXX</string>
    <key>aps-environment</key>
    <string>development</string> // set to 'production' for non-development
    ]]>
 </Entitlements>
```
