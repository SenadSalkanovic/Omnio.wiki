# Installation

There are three ways to host a library. Pick one.

| Host | Best for |
| --- | --- |
| [From source](#from-source) | A Linux or Windows machine you manage in a terminal |
| [Omnio Server](Desktop-Apps#omnio-server) | A Windows or Linux PC, no terminal |
| [Omnio Server for Android](https://github.com/SenadSalkanovic/Omnio/blob/main/android-server/README.md) | A spare Android 10+ phone |

## From source

You need Node.js 22 (22.12 or later), npm, and a C/C++ toolchain if native
dependencies have no prebuilt binaries.

```sh
git clone https://github.com/SenadSalkanovic/Omnio.git
cd Omnio
npm ci
cp .env.example .env          # PowerShell: Copy-Item .env.example .env
```

In `.env`:

- set `ADMIN_PASSWORD` (12 characters or more; admin sign-in stays off without it);
- leave `JWT_SECRET` empty, the server generates one;
- keep `API_HOST=127.0.0.1`.

```sh
npm run build:web
npm run server                # leave running
```

In a second terminal:

```sh
npm run admin
```

The web app is at <http://127.0.0.1:4000> and the admin panel at
<http://127.0.0.1:4002>. Continue with [First sign-in](First-Sign-In).

## Optional extras

**FFmpeg** adds video posters, browser-compatible previews, subtitles and HEIC
fallback decoding. Restart Omnio after installing it.

| Platform | Command |
| --- | --- |
| Windows | `winget install --exact --id Gyan.FFmpeg` |
| Debian / Ubuntu | `sudo apt install ffmpeg` |
| Arch Linux | `sudo pacman -S ffmpeg` |
| Fedora | `sudo dnf install ffmpeg` |

**Content search and face grouping:** run `npm run models:fetch` (about 227 MB)
and restart the server. Indexing runs locally in the background.

## Access from other devices

Put an HTTPS reverse proxy in front of the server. With Caddy, start from
[deploy/Caddyfile](https://github.com/SenadSalkanovic/Omnio/blob/main/deploy/Caddyfile), replace `example.com` with your domain,
point DNS at the machine and allow ports 80 and 443. Keep the rule that blocks
`/admin-api` on the public site, and keep the admin panel on loopback.

All settings are listed in [.env.example](https://github.com/SenadSalkanovic/Omnio/blob/main/.env.example).
