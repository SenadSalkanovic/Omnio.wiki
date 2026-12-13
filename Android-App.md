# Android app

Requires Android 10 or later. Build it with JDK 21 and Android SDK 36.1:

```sh
./gradlew :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`. Release builds are
described in [Releasing](https://github.com/SenadSalkanovic/Omnio/blob/main/docs/RELEASING.md).

## Connect

Enter your server's **HTTPS** address, a username and password, then choose
**Request device access** and approve the phone (see [First sign-in](First-Sign-In)).

<img src="images/android-sign-in.png" width="260" alt="Android sign-in">

## Screens

| Photos | Viewer | Swipe review |
| --- | --- | --- |
| <img src="images/android-photos.png" width="260" alt="Photos"> | <img src="images/android-viewer.png" width="260" alt="Viewer"> | <img src="images/android-swipe.png" width="260" alt="Swipe review"> |
| Grouped by day; a green dot marks synced items. | Favorite, share, download, delete. | Go through your library one by one: keep or delete. |

| Drive | Albums | Settings |
| --- | --- | --- |
| <img src="images/android-drive.png" width="260" alt="Drive"> | <img src="images/android-albums.png" width="260" alt="Albums"> | <img src="images/android-settings.png" width="260" alt="Settings"> |
| Folders and files, upload and download. | Create albums and share their links. | Backup, phone storage, appearance, account, updates. |

> Deleting from the cloud cannot be undone in the app.
