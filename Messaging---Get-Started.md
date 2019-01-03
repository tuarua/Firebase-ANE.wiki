> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/cloud-messaging/)
> 

#### Add Firebase to your iOS project

##### Upload your APNs authentication key

Upload your APNs authentication key to Firebase. If you don't already have an APNs authentication key, see [Configuring APNs with FCM](https://github.com/tuarua/Firebase-ANE/wiki/Messaging---Configuring-APNs-with-FCM).

1. Inside your project in the Firebase console, select the gear icon, select **Project Settings**, and then select the **Cloud Messaging** tab.

2. In **APNs authentication key** under **iOS app configuration**, click the **Upload** button.

3. Browse to the location where you saved your key, select it, and click **Open**. Add the key ID for the key (available in **Certificates, Identifiers & Profiles** in the [Apple Developer Member Center](https://developer.apple.com/membercenter/index.action)) and click **Upload**.

#### Register for remote notifications

```actionscript
private var messaging:MessagingANE;
...
messaging = MessagingANE.messaging;
messaging.addEventListener(MessagingEvent.ON_MESSAGE_RECEIVED, onMessageReceived);

private function onMessageReceived(event:MessagingEvent):void {
    var remoteMessage:RemoteMessage = event.remoteMessage;
}
```

#### Retrieve the current registration token

When you need to retrieve the current token, call the messaging.token getter. This returns null if the token has not yet been generated.

```actionscript
trace("FCM Token: ", messaging.token);
```

#### Monitor token generation

```actionscript
messaging.addEventListener(MessagingEvent.ON_TOKEN_REFRESHED, onTokenRefreshed);

private function onTokenRefreshed(event:MessagingEvent):void {
    trace("FCM Refreshed Token: " + event.token);
}

```

#### Sending test message with Postman

- Import `native_extension/MessagingANE/Firebase.postman_collection.json` into Postman
- Update [KEY SERVER ID] value with *Project Settings > Cloud Messaging > Server Key* from the [Firebase Console](https://console.firebase.google.com) 

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/postman1.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/postman1.png)

- Update [YOUR FCM TOKEN] value with the latest FCM Token

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/postman2.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/postman2.png)

- Click Send

See this link for all possible keys in the payloads: [https://firebase.google.com/docs/cloud-messaging/http-server-ref#notification-payload-support](https://firebase.google.com/docs/cloud-messaging/http-server-ref#notification-payload-support)