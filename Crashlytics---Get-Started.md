> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/crashlytics/get-started)

#### Before you begin

Enable Crashlytics: 

Click **Set up Crashlytics** in the [Firebase console](https://console.firebase.google.com/project/_/crashlytics).

#### Initializing Crashlytics

You must initialize Firebase before any Firebase reference is created or used. If you have already done this for another Firebase feature, you can skip this step.

````actionscript
FirebaseANE.init();
````

````actionscript
var crashlytics:CrashlyticsANE = CrashlyticsANE.crashlytics;
````