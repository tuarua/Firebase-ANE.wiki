## Android

##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

Secondly, complete the _Configuring the ANE_ section for [Remote Config](https://github.com/tuarua/Firebase-ANE/wiki/Remote-Config---Configuring-the-ANE).

Add the following to your _**air_package.json**_.

_This is the full set of Vision components. Delete entries not required._

```xml
{
  
  "dependencies": {

    "com.tuarua.firebase.VisionANE": "0.14.0",
    "com.tuarua.firebase.VisionCloudTextANE": "0.14.0",
    "com.tuarua.firebase.VisionCloudDocumentANE": "0.14.0",
    "com.tuarua.firebase.VisionCloudLabelANE": "0.14.0",
    "com.tuarua.firebase.VisionLandmarkANE": "0.14.0",
    "com.tuarua.firebase.ModelInterpreterANE": "0.14.0",
    "com.tuarua.firebase.FirebaseVisionAssets": "0.14.0",
  }
}
```