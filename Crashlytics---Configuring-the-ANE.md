
##### The ANE + Dependencies

Firstly, complete the _Configuring the ANE_ section for [Analytics](https://github.com/tuarua/Firebase-ANE/wiki/Analytics---Configuring-the-ANE).

Add the following to your _**air_package.json**_.

```json
{
  "dependencies": {

    "com.tuarua.firebase.CrashlyticsANE": "0.14.0",
  }
}
```

Then run the install command

```bash
./air-tools install
```