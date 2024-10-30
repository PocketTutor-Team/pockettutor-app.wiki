Fix major bugs in Pocket Tutor

The credential bug:
Checked the code if implementation is done properly: https://medium.com/@vats.com/integrate-credential-manager-with-google-sign-in-in-kotlin-607214bf8be8, based on this link our implementation is almost the same.

Rechecked the code from the official website of developpers, where the code was inspired from: https://developer.android.com/identity/sign-in/credential-manager-siwg, seems to be fine.

Rechecked the code from the official firebase website: https://firebase.google.com/docs/auth/android/google-signin, seems to be fine.

Tried to put the SHA-256 on firebase but doesn't change anything. (I'm desperate)

Looked at: https://proandroiddev.com/google-sign-in-with-credential-manager-c54762376170,
 https://developers.google.com/identity/sign-in/android/legacy-sign-in,
 but doesn't seem to help.