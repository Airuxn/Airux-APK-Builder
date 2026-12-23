# Development

[← Documentation](README.md)

## Layout

```
apk_builder.py                 tkinter application
builder_core.py                checks, log classification, slug, APK search
Start.sh                       launcher
Airux-APK-Builder.desktop      placeholder desktop entry
scripts/install-desktop.sh     writes a launcher that points at this clone
scripts/check-setup.sh         local toolchain smoke check
tests/test_apk_builder.py      helper tests and shell syntax checks
docs/                          usage, development, demo recording
.github/workflows/ci.yml       Ruff, pip-audit, pytest, ShellCheck
.github/workflows/codeql.yml   CodeQL for Python and GitHub Actions
```

## Tests

```bash
python3 -m py_compile apk_builder.py builder_core.py
ruff check .
pip-audit -r requirements-dev.txt
pytest -q
bash scripts/check-setup.sh
```

CI on `main` and pull requests runs the same checks on Python 3.12, uploads coverage to
Codecov, and ShellChecks `Start.sh` and `scripts/*.sh`. CodeQL and Dependabot run on GitHub.

Coverage is scoped to `builder_core.py`. [`codecov.yml`](../codecov.yml) ignores the GUI,
tests, shell scripts, and the desktop entry. The badge is the helper suite: log
classification, slug parsing, APK discovery, environment checks. The window is checked by
`py_compile` and by running it on a Linux desktop.

Worker threads must not call Tk. `ApkBuilderApp.call_on_ui` queues a callback;
`_drain_ui_jobs` runs it on the main thread. Preflight tiles and the build log use that queue.

## Demo video

`docs/images/ui_walkthrough.mp4` is a screen recording of the real window: header, preflight
tiles after Node / Android / EAS checks, project and output fields, and the welcome log.
No APK was built for that recording.
