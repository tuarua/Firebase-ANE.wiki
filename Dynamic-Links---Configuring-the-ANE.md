## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

```xml
<extensions>
    <extensionID>com.tuarua.firebase.DynamicLinksANE</extensionID>
    <extensionID>com.google.firebase.firebase-dynamic-links-ktx</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update **_yourcompany.com_** with your domain.

```xml
<manifest android:installLocation="auto">
    <uses-permission android:name="android.permission.INTERNET"/>
    ...
    <application android:enabled="true">
        <intent-filter>
            <action android:name="android.intent.action.VIEW"/>
            <category android:name="android.intent.category.DEFAULT"/>
            <category android:name="android.intent.category.BROWSABLE"/>
            <data android:host="yourcompany.com" android:scheme="http"/>
            <data android:host="yourcompany.com" android:scheme="https"/>
        </intent-filter>
        ...
        <service android:name="com.google.firebase.components.ComponentDiscoveryService" >
            <meta-data
                 android:name="com.google.firebase.components:com.google.firebase.dynamiclinks.internal.FirebaseDynamicLinkRegistrar"
                 android:value="com.google.firebase.components.ComponentRegistrar" />
            <meta-data
                 android:name="com.google.firebase.components:com.google.firebase.dynamiclinks.ktx.FirebaseDynamicLinksRegistrar"
                 android:value="com.google.firebase.components.ComponentRegistrar" />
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
    <extensionID>com.tuarua.firebase.DynamicLinksANE</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest. Update **_yourCustomScheme_** with your applications custom url scheme.

```xml
<InfoAdditions>
    <![CDATA[
        <key>CFBundleURLTypes</key>
        <array>
            <dict>
                <key>CFBundleURLSchemes</key>
                <array>
                    <string>yourCustomScheme</string>
                </array>
            </dict>
        </array>
        ...
    ]]>
</InfoAdditions>
```

Update **_abc123_** with your app code as per the [Firebase docs](https://firebase.google.com/docs/dynamic-links/ios/create#set-up-firebase-and-the-dynamic-links-sdk)

```xml
<Entitlements>
    <![CDATA[
        <key>com.apple.developer.associated-domains</key>
        <array>
            <string>applinks:abc123.app.goo.gl</string>
        </array>
	]]>
</Entitlements>
```
