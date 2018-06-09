> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/auth/ios/manage-users)

#### Update a user's profile

You can update a user's basic profile information—the user's display name and profile photo URL—with the updateProfile() method. For example:

````actionscript
auth.currentUser.updateProfile("FireAceOfBase", "https://cdn0.iconfinder.com/data/icons/user-pictures/100/matureman1-512.png");
````

#### Set a user's email address

You can set a user's email address with the **updateEmail()** method. For example:

````actionscript
auth.currentUser.updateEmail("a@b.test");
````

#### Send a user a verification email

You can send an address verification email to a user with the sendEmailVerification() method. For example:

````actionscript
auth.currentUser.sendEmailVerification();
````

You can customize the email template that is used in Authentication section of the [Firebase console](https://console.firebase.google.com/), 
on the Email Templates page. See [Email Templates](https://support.google.com/firebase/answer/7000714) in Firebase Help Center.

It is also possible to pass state via a [continue URL](https://firebase.google.com/docs/auth/ios/passing-state-in-email-actions) 
to redirect back to the app when sending a verification email.

Additionally you can localize the verification email by updating the language code on the Auth instance before sending the email. For example:

````actionscript
auth.languageCode = "fr";
````

#### Set a user's password

You can set a user's password with the **updatePassword()** method. For example:

````actionscript
auth.currentUser.updatePassword("newpass");
````

#### Send a password reset email

You can send a password reset email to a user with the **sendPasswordResetEmail()** method. For example:

````actionscript
auth.sendPasswordResetEmail("test@test.com");
````

You can customize the email template that is used in Authentication section of the [Firebase console](https://console.firebase.google.com/), 
on the Email Templates page. See Email Templates in Firebase Help Center.

It is also possible to pass state via a [continue URL](https://firebase.google.com/docs/auth/ios/passing-state-in-email-actions) 
to redirect back to the app when sending a password reset email.

Additionally you can localize the password reset email by updating the language code on the Auth instance before sending the email. For example:

````actionscript
auth.languageCode = "fr";
````

You can also send password reset emails from the Firebase console.

#### Delete a user

You can delete a user account with the **remove()** method. For example:

````actionscript
auth.currentUser.remove();
````

You can also delete users from the Authentication section of the [Firebase console](https://console.firebase.google.com/), on the Users page.

#### Re-authenticate a user

Some security-sensitive actions—such as deleting an account, setting a primary email address, and changing a 
password—require that the user has recently signed in. If you perform one of these actions, and the user signed 
in too long ago, the action fails with the **AuthErrorCode.CREDENTIAL_TOO_OLD** error. When this happens, re-authenticate 
the user by getting new sign-in credentials from the user and passing the credentials to **reauthenticate**. For example:

````actionscript
var credential:AuthCredential;
auth.currentUser.reauthenticate(credential);
````