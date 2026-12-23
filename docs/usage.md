# Usage

[← Documentation](README.md)

Start the app with `./Start.sh` or `python3 apk_builder.py`. The window title is
**Airux Tech · APK Builder**. Labels in the window are Dutch.

## Preflight

Three tiles run on startup and again when you click **Alles testen** or a single tile:

| Tile | Check |
| --- | --- |
| Node.js | `node --version` and `npx --version` |
| Android SDK | `ANDROID_HOME` if set, otherwise `~/Android/Sdk`, must be a directory |
| Expo / EAS | `npx eas-cli whoami` exits 0 |

A green tile means the check returned success. A red tile means it failed. Click a tile to run that check again.

## Project folder

The project field must resolve to a directory that contains `eas.json`:

- the path you choose, or
- `<path>/mobile`, or
- `<path>/apps/mobile`

The Expo slug used in the output filename comes from `app.json` (`expo.slug`, lowercased, spaces replaced with `-`). If that file is missing, the slug is `app`.

Set `AIRUX_APK_DEFAULT_PROJECT` before launch to prefill the field.

## Build

**Build APK** runs this command in the resolved project directory:

```bash
npx eas-cli build -p android --profile preview --local
```

The process inherits the environment, sets `ANDROID_HOME` when the SDK directory exists, and sets `JAVA_HOME` to `~/.local/jdk-17` when that JDK is present and `JAVA_HOME` is unset.

On success the newest `.apk` under the project is copied into the output folder. Cache directories named `node_modules`, `.gradle`, and `intermediates` are skipped.

| Artefact | Name |
| --- | --- |
| APK | `airux-tech-{slug}-{stamp}.apk` |
| Success log | `airux-tech-{slug}-{stamp}.success.log` |
| Failed log | `airux-tech-{slug}-{stamp}.failed.log` |

`stamp` is the local time at the start of the build, `YYYYMMDD-HHMM`. If that APK name already exists, a nanosecond suffix from the source file is added.

The default output folder is `~/Desktop`. **Map openen** stays disabled until an APK has been copied. **Log exporteren** writes the current log through a save dialog. **Ecosysteem** opens `AIRUX_BRAND_URL`, or `https://the-airux-ecosystem.vercel.app/` when that variable is unset.

The footer reminds you to share the APK through Drive, not WhatsApp.
