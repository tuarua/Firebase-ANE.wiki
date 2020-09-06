
##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

Add the following to your _**air_package.json**_.

```json
{
  "dependencies": {

    "com.tuarua.firebase.FirestoreANE": "0.14.0",
  }
}
```

Then run the install command

```bash
./air-tools install
```

-------------

## iOS

##### The ANE + Dependencies

>N.B. You must use a **Mac** to build an **iOS** app using this ANE. Windows is **NOT** supported.


You will also need to package **gRPCCertificates.bundle** in the root when packaging your AIR app.

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/firestore-package.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/firestore-package.png)
