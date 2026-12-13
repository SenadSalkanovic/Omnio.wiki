# Desktop apps

Two separate apps for Windows and Linux. Install one or both.

## Omnio (client)

The web gallery in a native window, plus **folders that upload themselves**.

![Folder sync sign-in](images/desktop-client.png)

1. Enter the server address and choose **Ask for approval**.
2. Approve the device in the admin panel, then sign in.
3. Add a folder under **Watched folders**.

Photos and videos go to the gallery, everything else to Drive with the same
folder structure. Sync is **upload only**: deleting a file on the computer never
deletes it from the library. Closing the window keeps the app in the tray.

Build instructions and details: [desktop/README.md](https://github.com/SenadSalkanovic/Omnio/blob/main/desktop/README.md).

## Omnio Server

Runs the library on this PC without a terminal or a separate Node install.

![Omnio Server](images/desktop-server.png)

Choose a storage folder and admin credentials under **Settings**, press
**Start**, then open **Administration**. FFmpeg is not bundled; set its path under
**Advanced** if it is not on `PATH`. Only the tray's **Quit** stops the server.

Details: [desktop-server/README.md](https://github.com/SenadSalkanovic/Omnio/blob/main/desktop-server/README.md).
