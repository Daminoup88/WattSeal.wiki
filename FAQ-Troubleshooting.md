# ❓ FAQ & Troubleshooting

**The UI won't launch or looks broken.**

Force the software renderer by setting `ICED_BACKEND=tiny-skia` and then running WattSeal from the terminal. WattSeal also retries with this automatically if the default renderer fails on Windows.

**CPU power looks like a rough guess, not a real reading.**

You're running without admin (Windows) or root (Linux), or you're on macOS. See [Platform Support](Platform-Support).

**No tray icon on Linux.**

Install `libappindicator` or `libayatana-appindicator`. Without either, WattSeal runs without one, reopen the dashboard by re-running the executable.

**Where's my data stored?**

`power_monitoring.db`, SQLite, in a per-OS folder (see [Where is my data](Platform-Support#where-is-my-data)). Nothing leaves your machine unless you set up [MQTT](MQTT-Integration).

Open **Settings** → **Open data folder** to see the location, or override it with `--data-dir <PATH>` (data in the current directory is not migrated).

**Where are the logs?**

Open **Settings** → **Open log folder**. Logs are rotated, with the last 3 kept.

**I lost my data after an update.**

From WattSeal 1.0.* to 1.1.*, the database was moved from the binary directory to a per-OS folder. WattSeal migrates the old database automatically, but if you ran with `--data-dir` or moved the executable, it won't find it. Copy `power_monitoring.db` from the old location to the new one (see **Where is my data stored?** above).

**Closing the window stops the app?**

No, it keeps running in the background/tray. Pick "close everything" in the close dialog, or use the tray menu, to fully exit.

**Can I run it on a headless server?**

Yes, use `--headless`. See [CLI Reference](CLI-Reference).

**GPU shows no data.**

NVIDIA, AMD, and Intel GPUs are supported, see [Platform Support](Platform-Support).

**How do I uninstall?**

Delete the executable and `power_monitoring.db`. On Windows, if you installed the CPU driver, remove it first as Administrator: `WattSeal-windows.exe --uninstall-cpu-driver`, then you can uninstall it normally from the applications list.
