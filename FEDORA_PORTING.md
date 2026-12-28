# Fedora Linux porting notes

Personal, experimental fork of [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos)
for building and testing the shared cross-platform client on Fedora Linux.

- **Status:** experimental; no release binaries are published here yet.
- **Not official Telegram:** this fork does not represent Telegram Messenger and is not Telegram Desktop.
- **Last verified:** 2026-12-28.
- **Checked-out upstream:** branch `loom`, commit `aa53923a4`; Loom submodule `af3bd481c`.
- **Tested machine:** Fedora 45, GNOME on Wayland, AMD Radeon 660M/680M (`amdgpu`, Vulkan).
- **Build environment used for verification:** Ubuntu 24.04 Docker image `swift:6.4.4-noble` with Swift 6.4.4; the resulting Linux binary and archive were run on Fedora 45.

## What this fork is

Upstream describes the repository as one cross-platform implementation: the Swift packages and
Loom screens are shared by macOS, Linux and Windows, and `packages/TelegramHost` contains the
Linux/Windows program called `Telegram`. Upstream has no official Linux download yet; Linux and
Windows are built from source.

This fork is a personal Fedora 45 workspace for:

1. building the current `loom` tree on Fedora/Linux and running it on a real GNOME Wayland desktop;
2. verifying real-desktop behavior, packaging and helper services;
3. investigating upstream launch issues without duplicating already claimed work;
4. preparing small, focused fixes for upstream `loom` when a reproducible Fedora issue is found.

This fork currently tracks upstream. The documentation branch `fedora-porting` is the fork's
default branch; `loom` is synchronized with upstream `loom`; `fedora-idle-redraw` is a topic
branch used for investigation and has no product changes committed at the time of writing.

## Verified working

- Fresh Debug build from upstream `loom` (`TelegramHost/build.py --engine <folder>`) on Fedora 45.
- Sample account mode (`--sample <media-folder>`) opens the chat list and chat history.
- Chat list, chat rows, buttons and chat navigation respond (manual checks).
- Messages, photos and files from the seeded sample account appear.
- An inline animated sticker renders after seeding `<media-folder>/sticker.tgs` (tested with
  `birthday_cake.tgs` from the bundled animation resources). With an empty sample media folder,
  sample stickers are expected to be absent.
- A local Debug archive was built with all 13 helper services and ran on Fedora without Docker.
  The local archive is under `.build/fedora/` and is not committed or published.

The fresh build used all 13 helper services; media/document decoding, animation rendering and
other isolated helpers are separate processes on Linux. A packaged archive includes the Swift
runtime libraries those helpers need; when running the un-packaged `.build/debug/Telegram`
directly, make sure the helper processes can find the Swift runtime.

## Known limitations and observations

- **Real sign-in needs your own API credentials.** `--production` reaches Telegram production
  servers, but `packages/ApiCredentials/Sources/ApiCredentials/Config.swift` falls back to the
  test `api_id = 9` and its test hash. Production answers `API_ID_INVALID` for
  `auth.sendCode`, `auth.exportLoginToken` and `auth.initPasskeyLogin` until you set:

  ```sh
  export TELEGRAM_API_ID=...
  export TELEGRAM_API_HASH=...
  packages/TelegramHost/.build/debug/Telegram --root <folder> --production
  ```

  Get an `api_id` and `api_hash` for your own application at
  <https://my.telegram.org/apps> (or <https://core.telegram.org/api/obtaining_api_id>), then
  restart the isolated production profile. Do not commit credentials, API hashes, codes or chat
  data. On 2026-12-28 a fresh `--production` launch without these variables reached DC1 but
  failed with `API_ID_INVALID`; real sign-in remains to be verified after setting them.
- **Sample account network state is synthetic.** `OfflineAccountSeed` writes a disabled-by-design
  SOCKS proxy (`127.0.0.1:9`) and starts from `.waitingForNetwork`; with
  `TG_OFFLINE_SEED_ONLINE=1` it can report `online` and then return to `connecting`. The header
  proxy spinner in `--sample` is therefore fixture behavior, not proof of a production proxy bug.
- **`stickers.setContents` warning.** Reaching the sticker set with initial `nil` produces
  `Rejected arguments for stickers.setContents (1 supplied)`; this is a harmless initial call.
  Do not confuse it with missing sticker media.
- **Capture tooling.** `--shot --tree` captures a snapshot at the end of a run; when the sample
  account transitions through `online` and back to `connecting`, the captured tree and runtime
  state can disagree. Manual/focused-window runs did not reproduce a lost header update in the
  normal app path, so this is not reported as a production bug.
- **Idle rendering in the current upstream pin.** Loom `#3941` and `#3944` (turning indicators
  without a full Swift repaint) and app `#4442` (pause inactive header updates) are already in
  this pin. In an isolated Mutter Wayland session with the sample profile, an untouched focused
  window measured approximately **0.09 CPU cores** at idle; with the sample connecting spinner
  active it was around **0.29 cores**. Remaining cost is mostly the 60 Hz connection ring.
  App PR `#6084` (open at the time of writing) moves Loom to `72bfe3be7` with further fixes.
- **No Linux binary from upstream or this fork.** Checked upstream GitHub Releases and Actions
  artifacts on 2026-12-28: no prebuilt Linux client. No release artifact exists in this fork yet.

## Build and run on Fedora

Upstream maintains the authoritative fresh-clone instructions in
[`packages/TelegramHost/README.md`](https://github.com/TelegramMessenger/telegram-macos/blob/loom/packages/TelegramHost/README.md#from-a-fresh-clone-on-linux).
For Fedora, its package list is:

```sh
sudo dnf install -y ca-certificates curl git python3 clang18 lld18 llvm18 cmake ninja-build meson nasm gperf make perl pkgconf-pkg-config gcc \
    alsa-lib-devel pulseaudio-libs-devel pipewire-devel glib2-devel mesa-libgbm-devel libdrm-devel libglvnd-devel zlib-ng-compat-devel \
    libX11-devel libXcomposite-devel libXdamage-devel libXext-devel libXfixes-devel libXrandr-devel libXtst-devel \
    fontconfig-devel freetype-devel libxkbcommon-devel libxkbcommon-x11-devel libxcb-devel webkit2gtk4.1-devel
```

Install Swift 6.2 or newer and Rust (rustup). Clone this fork's synchronized `loom` branch and
initialize the submodules, including the engine submodules:

```sh
git clone --branch loom https://github.com/umberto16/telegram-macos.git
cd telegram-macos
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init -- \
  packages/Loom third-party/widget-sandbox submodules/tlottie submodules/tinyasr \
  submodules/libprisma submodules/tg_owt submodules/tgcalls
git clone --filter=blob:none --single-branch --branch loom-macos-pin \
  https://github.com/TelegramMessenger/Telegram-iOS.git submodules/telegram-ios
git -C submodules/telegram-ios submodule update --init -- third-party/mtproto-engine third-party/td/td
python3 -B tools/engine/stage.py ../telegram-engine
packages/TelegramHost/build.py --engine ../telegram-engine
```

Run the Debug program with the offline sample account:

```sh
packages/TelegramHost/.build/debug/Telegram --root /tmp/telegram-root --sample /tmp/telegram-media
```

For the real Telegram servers use `--production` (and your own API ID per the upstream forking
rules). To package a standalone Linux folder/archive, upstream documents:

```sh
python3 -B tools/package-app/package.py --tree packages/TelegramHost Telegram-linux-x86_64
```

The package needs a Vulkan driver, matching/newer glibc and libstdc++, and fonts. Check
`tools/package-app/ubuntu-22.04.Dockerfile` for an older-system build.

### Reproduced build shortcut (Docker)

The verification for this fork was built on Fedora 45 using an Ubuntu 24.04 container rather than
a native Fedora Swift toolchain: run `swift:6.4.4-noble`, install the Ubuntu dependencies from
`packages/TelegramHost/README.md`, stage the engine with `tools/engine/stage.py`, build with
`packages/TelegramHost/build.py --engine <engine> --jobs 2`, then run or package the produced
Debug build on Fedora. Native Fedora Swift toolchain builds are documented upstream but have not
been verified by this fork yet.

## Upstream status and links

Upstream tracks Linux/Windows launch work in these open issues (checked 2026-12-28):

- [#1244 — Run the full client on Windows and Linux](https://github.com/TelegramMessenger/telegram-macos/issues/1244) (umbrella)
- [#3884 — Use the app on real Linux and Windows computers and fix what fails](https://github.com/TelegramMessenger/telegram-macos/issues/3884)
- [#3882 — What a person can't do yet in the Linux and Windows app](https://github.com/TelegramMessenger/telegram-macos/issues/3882)
- [#3883 — Open every page and list what doesn't answer](https://github.com/TelegramMessenger/telegram-macos/issues/3883)
- [#3885 — Delete hooks and other layers the app no longer needs](https://github.com/TelegramMessenger/telegram-macos/issues/3885)
- [#3293 — Emoji, stickers, search and other shared screens on Linux](https://github.com/TelegramMessenger/telegram-macos/issues/3293)
- [#3299 — Run media and document helpers as separate processes](https://github.com/TelegramMessenger/telegram-macos/issues/3299)
- [#3300 — TelegramCoreBackend: one engine package on all systems](https://github.com/TelegramMessenger/telegram-macos/issues/3300)
- [#3301 — The chat and the chat list on Linux](https://github.com/TelegramMessenger/telegram-macos/issues/3301)
- [#3284 — Start the app on Linux: sign-in, accounts and the main window](https://github.com/TelegramMessenger/telegram-macos/issues/3284)
- [#2844 — Finish the Linux platform services the app needs](https://github.com/TelegramMessenger/telegram-macos/issues/2844)
- [Loom #3286 — Desktop: play spinners, typing dots and loading rings without repainting the window](https://github.com/TelegramMessenger/Loom/issues/3286)
- [App PR #6084 — Loom moves to 72bfe3be7 (open)](https://github.com/TelegramMessenger/telegram-macos/pull/6084)
- [App PR #4687 — Stop idle background timers and suspend hidden rendering (open)](https://github.com/TelegramMessenger/telegram-macos/pull/4687)

Before starting work, check the latest comments and linked PRs in the relevant issue. Follow
[`docs/CROSS_PLATFORM_TASKS.md`](https://github.com/TelegramMessenger/telegram-macos/blob/loom/docs/CROSS_PLATFORM_TASKS.md)
and the upstream contributing guide; do not duplicate an already claimed task.

## Forking and distribution notes

This fork is GPLv2, like upstream. For any public distribution or fork:

1. get your own Telegram API ID;
2. do not call an unofficial build "Telegram" without making its unofficial status clear;
3. do not use the standard Telegram logo;
4. follow Telegram's security guidelines and publish the corresponding source under the GPL.
