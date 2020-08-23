## Android

##### The ANE + Dependencies

The following are the required minimum ANEs for using Firebase.
Regardless of which Firebase module(s) you choose to use your project must have the following:

```xml
<extensions>
    <extensionID>com.tuarua.frekotlin</extensionID>
    <extensionID>org.greenrobot.eventbus</extensionID>
    <extensionID>com.google.code.gson.gson</extensionID>
    <extensionID>androidx.legacy.legacy-support-v4</extensionID>
    <extensionID>com.google.android.gms.play-services-measurement</extensionID>
    <extensionID>com.google.android.gms.play-services-base</extensionID>
    <extensionID>com.google.firebase.firebase-components</extensionID>
    <extensionID>com.google.firebase.firebase-analytics-ktx</extensionID>
    <extensionID>com.google.firebase.firebase-iid</extensionID>
    <extensionID>com.tuarua.firebase.FirebaseANE</extensionID>
    <extensionID>com.tuarua.firebase.AnalyticsANE</extensionID>
    
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update accordingly.

```xml
<application android:enabled="true">
    <meta-data
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />
    
    <service android:name="com.google.firebase.components.ComponentDiscoveryService" >
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.analytics.connector.internal.AnalyticsConnectorRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.iid.Registrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.ktx.FirebaseCommonKtxRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.analytics.ktx.FirebaseAnalyticsKtxRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
        <meta-data
            android:name="com.google.firebase.components:com.google.firebase.installations.FirebaseInstallationsRegistrar"
            android:value="com.google.firebase.components.ComponentRegistrar" />
    </service>
    
    <provider
        android:authorities="air.com.tuarua.firebaseane.example.firebaseinitprovider"
        android:name="com.google.firebase.provider.FirebaseInitProvider"
        android:exported="false"
        android:initOrder="100" />
    
    <receiver
        android:name="com.google.android.gms.measurement.AppMeasurementReceiver"
        android:enabled="true"
        android:exported="false" >
    </receiver>
    
    <receiver
        android:name="com.google.android.gms.measurement.AppMeasurementInstallReferrerReceiver"
        android:enabled="true"
        android:exported="true"
        android:permission="android.permission.INSTALL_PACKAGES" >
        <intent-filter>
            <action android:name="com.android.vending.INSTALL_REFERRER" />
        </intent-filter>
    </receiver> 
    
    <service
        android:name="com.google.android.gms.measurement.AppMeasurementService"
        android:enabled="true"
        android:exported="false" />
    <service
        android:name="com.google.android.gms.measurement.AppMeasurementJobService"
        android:enabled="true"
        android:exported="false"
        android:permission="android.permission.BIND_JOB_SERVICE" />
    
    <!-- iid -->
    <receiver
        android:name="com.google.firebase.iid.FirebaseInstanceIdReceiver"
        android:exported="true"
        android:permission="com.google.android.c2dm.permission.SEND" >
        <intent-filter>
            <action android:name="com.google.android.c2dm.intent.RECEIVE" />
    
            <category android:name="air.com.tuarua.firebaseane.example" />
        </intent-filter>
    </receiver>
    
    <service
        android:name="com.google.firebase.iid.FirebaseInstanceIdService"
        android:exported="true" >
        <intent-filter android:priority="-500" >
            <action android:name="com.google.firebase.INSTANCE_ID_EVENT" />
        </intent-filter>
    </service>
        
    ...
    
</application>
```

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

The following are the required minimum ANEs for using Firebase.
Regardless of which Firebase module(s) you choose to use your project must have the following:

```xml
<extensions>
    <extensionID>com.tuarua.firebase.FirebaseANE</extensionID>
    <extensionID>com.tuarua.firebase.AnalyticsANE</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest.

```xml
<InfoAdditions>
    <![CDATA[
        <key>MinimumOSVersion</key>
        <string>9.0</string>
        <key>FirebaseAutomaticScreenReportingEnabled</key>
        <false/>
        ...
    ]]>
</InfoAdditions>
```
