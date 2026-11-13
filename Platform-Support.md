# 🖥️ Platform Support

What WattSeal measures directly vs. estimates, by OS and component. General install steps live in the [README](https://github.com/Daminoup88/WattSeal#-install); this page covers what happens once it's running.

| | 🪟 Windows | 🐧 Linux | 🍎 macOS |
|---|:---:|:---:|:---:|
| CPU energy | ✅ | ✅ | Estimated |
| NVIDIA GPU | ✅ | ✅ | ❌ |
| AMD GPU | ✅ | ✅ | ❌ |
| Intel GPU | ✅ | ❌ | ❌ |
| RAM, disk, network | Estimated | Estimated | Estimated |
| Per-process breakdown | ✅ | ✅ | ✅ |
| Auto start on login | ✅ | ❌ | ❌ |

On Windows, admin privileges are only needed to install driver on first run. After that, WattSeal can run as a normal user.

On Linux, root is needed each time WattSeal starts, to read the RAPL energy file.

<details>
<summary><strong>Support without admin privileges</strong></summary>

| | 🪟 Windows | 🐧 Linux | 🍎 macOS |
|---|:---:|:---:|:---:|
| CPU energy | Estimated | Estimated | Estimated |
| NVIDIA GPU | ✅ | ✅ | ❌ |
| AMD GPU | ✅ | ✅ | ❌ |
| Intel GPU | ✅ | ❌ | ❌ |
| RAM, disk, network | Estimated | Estimated | Estimated |
| Per-process breakdown | ✅ | ✅ | ✅ |
| Auto start on login | ✅ | ❌ | ❌ |

</details>

## Where is my data?

| OS | Data | Logs |
|---|---|---|
| Windows | `%LOCALAPPDATA%\WattSeal` | same |
| macOS | `~/Library/Application Support/WattSeal` | same |
| Linux | `~/.local/share/wattseal` | `~/.local/state/wattseal` |

`--data-dir <PATH>` overrides it, with no migration of legacy data in the current directory.

## Rendering fallback

If the UI fails to start (older GPUs, VMs), WattSeal retries automatically with a software renderer. To force it:

```bash
ICED_BACKEND=tiny-skia
```

## Improving platform support

We want WattSeal to work well on all platforms, and welcome contributions to improve support, especially on Linux and macOS. If you have a machine with hardware WattSeal doesn't fully support yet, please open an issue or submit a pull request.

Check out the [contributing guide](https://github.com/Daminoup88/WattSeal/tree/main?tab=contributing-ov-file)
