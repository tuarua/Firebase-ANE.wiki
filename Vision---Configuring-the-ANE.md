## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

_The following are the lists of Extensions for the full set of Vision components. Delete entries not required._

```xml
<extensions>
    <extensionID>com.tuarua.frekotlin</extensionID>
    <extensionID>org.jetbrains.kotlinx.kotlinx-coroutines-android</extensionID>
    <extensionID>org.greenrobot.eventbus</extensionID>
    <extensionID>com.google.code.gson.gson</extensionID>
    <extensionID>com.android.support.support-v4</extensionID>
    <extensionID>com.google.android.gms.play-services-base</extensionID>
    <extensionID>com.google.android.gms.play-services-vision-image-label</extensionID>
    <extensionID>com.google.firebase.firebase-analytics</extensionID>
    <extensionID>com.google.firebase.firebase-iid</extensionID>
    <extensionID>com.google.firebase.firebase-ml-vision</extensionID>
    <extensionID>com.google.firebase.firebase-ml-natural-language</extensionID>
    <extensionID>com.google.firebase.firebase-ml-vision-face-model</extensionID>
    <extensionID>com.google.firebase.firebase-ml-model-interpreter</extensionID>
    <extensionID>com.tuarua.firebase.VisionANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionBarcodeANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionFaceANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionTextANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionCloudTextANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionCloudDocumentANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionLabelANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionCloudLabelANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionLandmarkANE</extensionID>
    <extensionID>com.tuarua.firebase.NaturalLanguageANE</extensionID>
    <extensionID>com.tuarua.firebase.ModelInterpreterANE</extensionID>
    ...
</extensions>
```

You will also need to include the following in your app manifest.

````xml
<manifest android:installLocation="auto">
    <uses-sdk android:minSdkVersion="19" android:targetSdkVersion="27" />
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.CAMERA" />
    ...
    <!-- If using Barcode and Camera input -->
    <uses-feature android:name="android.hardware.camera" android:required="false"  />
    <uses-feature android:name="android.hardware.camera.autofocus" />
    <uses-feature android:glEsVersion="0x00020000" android:required="true"/>
    <!--  -->
    <application android:enabled="true">
        <meta-data
            android:name="com.google.firebase.ml.vision.DEPENDENCIES"
            android:value="face,barcode,text,label" />
            <!-- To use multiple models: android:value="face,model2,model3" -->

        <!-- If using Barcode and Camera input -->
        <activity android:name="com.tuarua.firebase.ml.vision.PermissionActivity"
            android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />

        <activity android:excludeFromRecents="false" android:hardwareAccelerated="true">
           <intent-filter>
               <action android:name="android.intent.action.MAIN"/>
               <category android:name="android.intent.category.LAUNCHER"/>
           </intent-filter>
        </activity>
        ...
    </application>
    
</manifest>
`````

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

_The following are the lists of Extensions for the full set of Vision components. Delete entries not required._

````xml
<extensions>
    <extensionID>com.tuarua.firebase.VisionANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionBarcodeANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionFaceANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionTextANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionCloudTextANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionCloudDocumentANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionLabelANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionCloudLabelANE</extensionID>
    <extensionID>com.tuarua.firebase.VisionLandmarkANE</extensionID>
    <extensionID>com.tuarua.firebase.NaturalLanguageANE</extensionID>
    <extensionID>com.tuarua.firebase.ModelInterpreterANE</extensionID>
    ...
</extensions>
`````

You will also need to include the following in your app manifest.

````xml
<InfoAdditions>
    <![CDATA[
        <key>NSCameraUsageDescription</key>
        <string>You need to allow camera to use VisionANE Sample</string>
        ...
    ]]>
</InfoAdditions>
`````

You will also need to package **GoogleMVFaceDetectorResources.bundle** and **GoogleMVTextDetectorResources.bundle** in the root when packaging your AIR app if using Face and Text respectively.