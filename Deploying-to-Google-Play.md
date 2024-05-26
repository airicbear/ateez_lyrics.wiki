## Prerequisites

- Have a `upload-keystore.jks` file (see [tutorial](https://developer.android.com/studio/publish/app-signing.html))

- Have a `android/key.properties` file with the contents:

```
storePassword=***
keyPassword=***
keyAlias=upload
storeFile=upload-keystore.jks
```

## Steps

1. Update the app version in `pubspec.yaml` (give an appropriate version x.x.x and increment the number after the `+` sign)

2. Build the App Bundle

```
flutter build appbundle
```

3. Go to the [Google Play Console](https://play.google.com/console/)

4. Go to the Production tab

5. Click the "Create new release" button

6. Upload the app bundle (located at `build/app/outputs/bundle/release/app-release.aab`)

7. Provide description

8. Submit app for review