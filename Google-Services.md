# Firebase

Honestly I hate Google Firebase so not putting much here. Everything here **_shouldn't_** have to be modified anymore anyway.

The biggest pain was getting the signatures and package names of the app to match up in Firebase . So there's currently two versions of the app in Firebase: one for dev and one for prod.

Firebase is primarily used right now to send push notifications to devices. Firebase generates a JSON file that must be placed in the root directory of the android app. This JSON file also has the client id necessary for allowing the Google Sign In feature. That sign in feature took forever to figure out and I honestly don't really know how I did it. I believe I fixed it by linking my play store account to the Firebase account.