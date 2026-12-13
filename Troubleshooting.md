# Troubleshooting

| Problem | Check |
| --- | --- |
| "This device is not approved" | Approve it under **Devices** in the admin panel. |
| Admin sign-in is disabled | Set `ADMIN_PASSWORD` (12+ characters) and restart. |
| Android app lists photos but shows no pictures | Use an `https://` server address. Images are not loaded over plain HTTP, even in debug builds. |
| No video posters or previews | Install FFmpeg and restart the server. |
| Search only matches file names | Run `npm run models:fetch` and restart. |
| `NODE_MODULE_VERSION` error on start | You are on a different Node version than at install time. Use Node 22, or reinstall with `npm ci`. |
| Other devices cannot connect | The server is loopback only; set up an [HTTPS proxy](Installation#access-from-other-devices). |
| Desktop sync stopped | A sign-in, approval or quota problem pauses the queue; the reason is shown in the app. |
