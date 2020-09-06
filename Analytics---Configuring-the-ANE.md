## Android

##### The ANE + Dependencies

The following is the required minimum _**air_package.json**_ setup for using Firebase.

Regardless of which Firebase module(s) you choose to use your project must have the following:

```json
{
  "name": "firebase-sample",
  "version": "0.14.0",
  "appDescriptor": "src/Main-app.xml",
  "variables": {
  },
  "airDotPrefix": true,
  "appleTeamId": "XXXXXX",
  "repository": {
    "url": "https://tuarua.github.io/air/air_packages.json"
  },
  "dependencies": {
    "com.tuarua.firebase.FirebaseANE": "0.14.0",
    "com.tuarua.firebase.AnalyticsANE": "0.14.0",
  }
}
```

_**air-tools**_ now manages the AndroidManifest, InfoAdditions and Entitlements entries.

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.

The following are also required if building for iOS.

```json
{
  
  "dependencies": {
    
    "com.tuarua.firebase.FirebaseIosDependencies": "0.14.0",
    "com.tuarua.FreSwift": "4.5.0",
    "com.tuarua.AIRSDK_additions": "4.5.0"
  }
}
```
