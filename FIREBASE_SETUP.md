# Connect WireMinds to Firebase (shared accounts and data)

## 1. Create the project (about 5 minutes)
1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Add project**, name it `wireminds`, and finish (Google Analytics is optional).
3. In **Build → Firestore Database**, click **Create database**. Choose **Start in production mode** and a location close to Kenya (for example `europe-west1`).
4. In **Project settings (gear icon) → General**, scroll to **Your apps**, click the web icon `</>`, name the app `wireminds-web` and register it (no hosting needed).
5. Copy the `firebaseConfig` values shown: `apiKey`, `authDomain`, `projectId`, `appId`.

## 2. Paste the keys into the website
Open `index.html` and find `const WM_FIREBASE = { apiKey:'', ... }`. Fill in the four values, save, and upload the file to GitHub again.
These web keys are meant to be public. Your protection comes from the Firestore rules below, not from hiding the keys.

## 3. Set the Firestore rules
In **Firestore Database → Rules**, replace the text with the following and click **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /wm/{key} {
      allow read, write: if request.resource == null || request.resource.size() < 900000;
    }
  }
}
```

## Important: what this does and does not protect
This connects every device to one shared store, so accounts, schools, classes, students, quizzes and website enquiries are the same everywhere and update live.
It is **not yet secure**. These rules allow anyone who has the website to read and write that data, and portal logins are still checked inside the browser. Do not store real children's records until Firebase Authentication and per-user rules replace this (the next step).
Also, when two people save the same list at the same moment, the last save wins.
