# Security and backups

## How access is protected

- The server listens on loopback; only your HTTPS proxy is exposed.
- Every device must be approved before a user can sign in from it.
- The admin API is localhost only.
- Requests from unapproved devices are rate limited and logged.

Details: [docs/SECURITY.md](https://github.com/SenadSalkanovic/Omnio/blob/main/docs/SECURITY.md).

## File encryption

Set per user under **Users** in the admin panel.

| Mode | Protects against |
| --- | --- |
| None (default) | Nothing on disk |
| Username only | Casual browsing of the disk; the username is guessable |
| Secure | A copied library, as long as the recovery key is kept elsewhere |

For **Secure**, generate a recovery key and keep an offline copy, apart from the
data and its backups. **Without the key the files cannot be recovered.** File
names, dates and search data stay readable in the database.

Back up before changing the mode of an existing library.

## Backups

Stop the server, then copy:

1. `.env`
2. the data folder (`DATA_ROOT`, default `data/`)
3. any per-user storage folders
4. the file-encryption key, **stored separately**

Do not include temporary-share storage. After restoring, check the files match
the database:

```sh
node scripts/verify-data.js /path/to/data
```

For encrypted libraries, see the [README](https://github.com/SenadSalkanovic/Omnio/blob/main/README.md#file-encryption).
