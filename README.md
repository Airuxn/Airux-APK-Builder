<div align="center">

<h1 align="center">
Airux-APK-Builder<br>

[![CI](https://github.com/Airuxn/Airux-APK-Builder/actions/workflows/ci.yml/badge.svg)](https://github.com/Airuxn/Airux-APK-Builder/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/Airuxn/Airux-APK-Builder/graph/badge.svg)](https://codecov.io/gh/Airuxn/Airux-APK-Builder)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

</h1>

### Local Expo EAS Android APK builds — desktop GUI, no cloud minutes

<table>
  <tr>
    <td align="center">
      <a href="docs/images/ui_walkthrough.mp4">
        <img src="docs/images/ui_walkthrough.webp" width="70%" alt="Airux APK Builder: preflight tiles, project and output paths, and the live build log">
      </a>
      <br />
      <sub><b>Desktop walkthrough</b> — preflight tiles, project and output paths, and the live build log. Recorded from the real tkinter app. No APK was built during the recording.</sub>
    </td>
  </tr>
</table>

**[Install](#quick-start)** · **[Documentation](#documentation)** · **[Requirements](#requirements)** · **[License](#license)**

One tkinter app that runs a local Expo EAS Android preview build and copies the newest APK into an output folder as `airux-tech-{slug}-{stamp}.apk`. The UI is in Dutch. Signing stays on the machine that runs the build.

<sub>By <a href="https://github.com/Airuxn">Airuxn</a> · tkinter · Linux</sub>

| Highlight | Detail |
| --- | --- |
| Build | `npx eas-cli build -p android --profile preview --local` |
| Preflight | Node.js, Android SDK, Expo / EAS login |
| Project | Folder with `eas.json`, or a parent that contains `mobile` or `apps/mobile` |
| Output | `airux-tech-{slug}-{stamp}.apk` plus a `.success.log` or `.failed.log` |
| Host | Linux desktop, Python 3.10+, Node.js 20+ |

</div>

---

## Quick start

**Linux** with a display, Python 3.10+ including `tkinter`, and the Android toolchain below.

```bash
git clone https://github.com/Airuxn/Airux-APK-Builder.git
cd Airux-APK-Builder
./Start.sh
```

`Start.sh` runs `python3 apk_builder.py`.

| Optional | Command / link |
| --- | --- |
| Desktop launcher | `bash scripts/install-desktop.sh` |
| Also copy the launcher | `bash scripts/install-desktop.sh "$HOME/Desktop/Airux-APK-Builder.desktop"` |
| Prefill the project field | `AIRUX_APK_DEFAULT_PROJECT` — directory that contains `eas.json` |
| Ecosysteem button URL | `AIRUX_BRAND_URL` (default `https://the-airux-ecosystem.vercel.app/`) |
| Toolchain smoke check | `bash scripts/check-setup.sh` |

## How it fits together

```mermaid
flowchart LR
  UI[tkinter GUI] --> Check[Preflight tiles]
  Check --> Node[node / npx]
  Check --> SDK[Android SDK]
  Check --> EAS[eas-cli whoami]
  UI --> Build["eas-cli build --local"]
  Build --> Find[Newest APK]
  Find --> Out["airux-tech slug stamp"]
  Build --> Log[Coloured build log]
```

The window is the product. [`builder_core.py`](builder_core.py) holds the checks, log classification, Expo slug, and APK search so those pieces can be tested without a display. Details: [docs/development.md](docs/development.md).

## Documentation

Full guides: **[docs/](docs/README.md)**

| Guide | Topics |
| --- | --- |
| [Usage](docs/usage.md) | Preflight, project path, output names, log export |
| [Development](docs/development.md) | Layout, tests, CI, coverage scope |
| [Security](SECURITY.md) | Local builds, credentials, reporting |
| [Changelog](CHANGELOG.md) | Release history |

## Requirements

| | |
| --- | --- |
| **OS** | Linux desktop (X11 or Wayland) with `tkinter` |
| **Python** | 3.10+ |
| **Node.js** | 20+ (`node` and `npx` on `PATH`) |
| **Android** | SDK at `ANDROID_HOME` or `~/Android/Sdk` |
| **JDK** | 17. If `JAVA_HOME` is unset and `~/.local/jdk-17/bin/java` exists, the build uses that JDK |
| **Expo** | `npx eas-cli login` for the account that owns the app |
| **Project** | Expo app folder with `eas.json` |

Share finished APKs through Drive or a similar file share. Messaging apps often block or corrupt APKs.

## Capabilities

- Local EAS preview builds — the GUI does not spend Expo cloud build minutes
- Clickable preflight tiles for Node.js, Android SDK, and Expo / EAS
- Live build log with error, warning, and success colours
- Copies the newest project APK to `airux-tech-{slug}-{stamp}.apk`
- Writes `airux-tech-{slug}-{stamp}.success.log` or `.failed.log` next to the APK
- Manual log export and an output-folder button after a successful copy
- Resolves `eas.json` in the chosen folder, in `mobile/`, or in `apps/mobile/`

## Development

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
ruff check .
pip-audit -r requirements-dev.txt
pytest -q
python3 -m py_compile apk_builder.py
bash scripts/check-setup.sh
```

Coverage on the badge is scoped to [`builder_core.py`](builder_core.py). The tkinter window stays outside that number — [docs/development.md](docs/development.md).

## License

Licensed under **[Apache License 2.0](LICENSE)** — commercial use allowed. Redistribution
must include [LICENSE](LICENSE) and [NOTICE](NOTICE) (copyright and **Airuxn** attribution).
For academic work, cite via [CITATION.cff](CITATION.cff).

<details>
<summary><b>Third-party components</b></summary>

Android packages are produced by [Expo](https://expo.dev/) and
[EAS CLI](https://docs.expo.dev/eas/). The app itself is Python and tkinter.
Those projects keep their own licenses.

</details>

## Support

Questions and bugs: [open an issue](https://github.com/Airuxn/Airux-APK-Builder/issues).
Security: [SECURITY.md](SECURITY.md).
Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">

⭐ **If this project has been useful, please star the repo.**

[![Star on GitHub](https://img.shields.io/github/stars/Airuxn/Airux-APK-Builder?style=social&label=Star)](https://github.com/Airuxn/Airux-APK-Builder)

</div>
