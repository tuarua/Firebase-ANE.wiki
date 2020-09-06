### Android

Create your Android app in [Firebase Console](https://console.firebase.google.com) 

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/firebase-project-screen-android.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/firebase-project-screen-android.png)

>Ensure you enter your AIR appId prefixed with **air** eg air.com.tuarua.firebaseane.example

Download **google-services.json** and save in your project root folder.


#### Apply the configuration

Change directory into the _native_extension/ane_ folder eg

```bash
cd /MyMac/dev/AIR/Firebase-ANE/example
```

```bash
./air-tools apply-firebase-config google-services.json
```

If using Windows for Android use Command Prompt

```bash
air-tools.bat apply-firebase-config google-services.json
```

-------------


### iOS

Create your iOS app in [Firebase Console](https://console.firebase.google.com) 

Ensure you enter your AIR appId with **NO air** prefix eg com.tuarua.firebaseane.example

Download and copy **GoogleService-Info.plist** into the src folder of your project.
You will need to package this file in the root when packaging your AIR app.

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/plist.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/plist.png)
