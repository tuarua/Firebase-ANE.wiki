
##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

Add the following to your _**air_package.json**_ and update the _firebase_*_ values to your own. These are for iOS as per the [Firebase docs](https://firebase.google.com/docs/dynamic-links/ios/create#set-up-firebase-and-the-dynamic-links-sdk)

```json
{
   "variables": {
     "firebase_associated_domain": "xxxx.app.goo.gl",
     "firebase_scheme_name": "xxxxx",
     "firebase_scheme_url": "com.googleusercontent.apps.xxxxx",
  },
  "dependencies": {

    "com.tuarua.firebase.DynamicLinksANE": "0.14.0",
  }
}
```

Then run the install command

```bash
./air-tools install
```