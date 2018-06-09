> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/auth/ios/start)

You can use Firebase Authentication to allow users to sign in to your app using one or more sign-in methods, 
including email address and password sign-in, and federated identity providers such as Google Sign-in and Facebook 
Login. This tutorial gets you started with Firebase Authentication by showing you how to add email address and 
password sign-in to your app.

#### Add Authentication to your app

````actionscript
import com.tuarua.firebase.AuthANE;

private var auth:AuthANE;

auth = AuthANE.auth;
````

#### Sign up new users

Create a form that allows new users to register with your app using their email address and a password. 
When a user completes the form, validate the email address and password provided by the user, 
then pass them to the **createUserWithEmailAndPassword()** method:

````actionscript
auth.createUserWithEmailAndPassword("test@test.com", "password", onNewUser);
````

#### Sign in existing users

````actionscript
auth.signIn(new EmailAuthCredential("test@test.com", "password"), onSignedIn);
````

#### Get user information

````actionscript
var user:FirebaseUser = auth.currentUser;
trace(user.displayName);
trace(user.email);
trace(user.photoUrl);
````