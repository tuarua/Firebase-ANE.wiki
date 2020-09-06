
##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

Add the following to your _**air_package.json**_ and update the _onesignal_app_id_ value to your own.

```json
{
    "variables": {
        "onesignal_app_id": "xxxx-x-x-x-xxxx",
        "onesignal_google_project_number": ""
  },
  "dependencies": {

      "com.tuarua.firebase.OneSignalANE": "0.14.0",
  }
}
```

Then run the install command

```bash
./air-tools install
```