### Firebase Invites is deprecated. You can create cross-platform invitation links that survive app installation using Firebase Dynamic Links. 

> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/invites/)

#### Before you begin

1. If you haven't yet connected your app to your Firebase project, do so from the [Firebase Console](https://console.firebase.google.com/).
2. If you haven't yet enabled Firebase Dynamic Links, do so from the [Firebase Console](https://console.firebase.google.com/) 
by opening the Dynamic Links section and accepting the terms of service if prompted. Because Firebase Invites is built 
on Firebase Dynamic Links, you must enable Firebase Dynamic Links to use Firebase Invites.
3. Implement [Google Sign-In](https://github.com/tuarua/Firebase-ANE/wiki/Google-Sign-In---Configuring-the-ANE) in your 
app. Users must be signed in with their Google Accounts to send invitations.

#### Enable your users to send app invites

Now that your app is ready to handle incoming invites correctly, it is time to enable your app to send invitations 
to the user's contacts.

Before a user can send Invites, the user must be signed in with their 
[Google Account](https://github.com/tuarua/Firebase-ANE/wiki/Google-Sign-In---Configuring-the-ANE).

Then, add **Send Invitation** buttons to your app. You can add this button as an option in your main menu, or add 
this button alongside your deep-linkable content, so that users can send specific content along with the 
invitation. See the [Firebase Invites best practices](https://firebase.google.com/docs/invites/best-practices).

When users tap your **Send Invitation** button, open the invitation dialog:

```actionscript
var invite:Invite = new Invite("5 Dollar offer", "Try this out!");
invite.deepLink = "http://example.com/offer/five_dollar_offer";
invite.callToActionText = "Install!";
invite.customImage = "https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_272x92dp.png";
invite.open();
```

##### Customize the invitation

When you create the invitation dialog, you must specify the title of the invitation dialog and the invitation message 
to send. You can also customize the image and deep link URL that get sent in the invitation, as in the example above.

|`Method`|`Channels `                |`Description`                       |
|:---------------|:------------------------------|:----------------------------|
|title|Email & SMS|**Required**: Sets the title of the invitation dialog.|
|message|Email & SMS|**Required**: Sets the default text of SMS invitations and the default subject of email invitations. This message can be edited by the sender in the invitation dialog. Cannot exceed 100 characters.|
|deepLink|Email & SMS|Sets the link into your app that is sent with invitations. Specify this to share specific content with the recipient, or to otherwise present a custom experience when a user opens your app from an invitation.|
|customImage|Email|Sets the URL of a custom image to include in email invitations. The image must be square and around 600x600 pixels. The image can be no larger than 4000x4000 pixels.|
|callToActionText|Email|Sets the call-to-action text of the button rendered in email invitations. Cannot exceed 32 characters.|
|emailHtmlContent|Email|**Android Only**: Sets the content of an email invitation. Set this to send rich HTML email invitations. Your HTML should include the placeholder string **%%APPINVITE_LINK_PLACEHOLDER%%**, which is replaced with the URL the recipient opens to accept the invitation. When you specify custom email messages, the **setDescription**, **customImage**, and **callToActionText** properties have no effect.|
|emailSubject|Email|**Android Only**: Required if **emailHtmlContent** property is set. Sets the subject line of email invitations.|

If you have another OS version of your app and you want to send an invitation that can be opened on Android in addition 
to iOS, set the **otherPlatformClientId** property before you open the invitation. For example:

```actionscript
invite.otherPlatformClientId = "com.example.myapp";
```

After the user sends the invitation, your app receives a callback to the **onInviteSent** method:

```actionscript
invites.addEventListener(InvitesEvent.SUCCESS, onInviteSent);

private function onInviteSent(event:InvitesEvent):void {
    for each (var id:String in event.ids) {
        trace("Invite sent to: " + id);
    }
}
```

#### Receive invitations

After you have configured your app, you must next enable your app to handle incoming app invites.

When a user selects an incoming app invite on their device, if the user has not yet installed your app, they can 
choose to install your app from its App Store page. When the user opens your app for the first time, it's 
important for your app to provide a personalized onboarding experience to increase the likelihood they will become 
an engaged, long-term user of your app. To help you do this, the InvitesANE provides the deeplink and invitation 
ID associated with the app invite received by the user.

```actionscript
import com.tuarua.firebase.InvitesANE;
import com.tuarua.firebase.invites.DynamicLinkResult;
import com.tuarua.firebase.invites.DynamicLinkError;

private var invites:InvitesANE;

invites = InvitesANE.invites;
invites.getDynamicLink(onGetDynamicLink);

private function onGetDynamicLink(dynamicLinkResult:DynamicLinkResult, error:DynamicLinkError):void {
    if (error) {
        trace("Dynamic Link error: " + error.errorID + " : " + error.message);
        return;
    }
    trace("Invitation Link: " + dynamicLinkResult.url
            + "\nInvitation Id: " + dynamicLinkResult.invitationId);
}

```
