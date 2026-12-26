## Firebase Configuration

Guardian uses Firebase for backend services.

1. Create a project at https://console.firebase.google.com/
2. Register an Android application.
3. Use the Android application ID from the project.
4. Enable Firebase Authentication.
5. Configure the required authentication provider.
6. Create a Cloud Firestore database.
7. Enable Firebase Storage if audio uploads are required.
8. Download the Firebase Android configuration file.
9. Place it at:

   android/app/google-services.json

10. Configure firebase_options.dart using your Firebase project details.

Never upload private service-account credentials or signing keys.
