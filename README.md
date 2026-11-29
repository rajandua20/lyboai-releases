# lyboai-releases

Public downloads for LyboAI. Source lives in private repositories; this
repository only holds release builds.

## Download

| | |
|---|---|
| **LYBO Studio 0.1.0** | [Windows](https://github.com/rajandua20/lyboai-releases/releases/download/studio-v0.1.0/LYBO-Studio-UserSetup-x64-0.1.0.exe) · [macOS Apple silicon](https://github.com/rajandua20/lyboai-releases/releases/download/studio-v0.1.0/LYBO-Studio-darwin-arm64-0.1.0.zip) · [macOS Intel](https://github.com/rajandua20/lyboai-releases/releases/download/studio-v0.1.0/LYBO-Studio-darwin-x64-0.1.0.zip) · [Linux .deb](https://github.com/rajandua20/lyboai-releases/releases/download/studio-v0.1.0/lybo-studio_0.1.0_amd64.deb) · [Linux .tar.gz](https://github.com/rajandua20/lyboai-releases/releases/download/studio-v0.1.0/lybo-studio-linux-x64-0.1.0.tar.gz) |
| **LyboAI Edge Runtime 0.5.0** | [Windows](https://github.com/rajandua20/lyboai-releases/releases/download/v0.5.0/lybo-windows.exe) · [Linux x64](https://github.com/rajandua20/lyboai-releases/releases/download/v0.5.0/lybo-linux-x64) |
| **LYBO Edge Shell 1.0.0** | [lybo-edge-shell-1.0.0.zip](https://github.com/rajandua20/lyboai-releases/releases/download/shell-v1.0.0/lybo-edge-shell-1.0.0.zip) |

The builds aren't code-signed yet. On Windows, choose **More info → Run anyway**.
On macOS, right-click the app and choose **Open** the first time.

## Release types

| Release tag | What | Assets |
|---|---|---|
| `v<version>` | LyboAI Edge Runtime CLI (`lybo`), the core of LYBO OS | `lybo-windows.exe` (Windows x64), `lybo-linux-x64` |
| `studio-v<version>` | **LYBO Studio**, the desktop editor for local models, on-device agents and LYBO OS apps | Windows setup `.exe` and zip, macOS `.zip` (Apple silicon and Intel), Linux `.tar.gz` and `.deb`, the `.vsix` extension, `SHA256SUMS.txt` |
| `shell-v<version>` | **LYBO Edge Shell**, the starter app with demo mini apps (Expo, Android and iOS) | `lybo-edge-shell-<version>.zip` and `.sha256` |

`studio/latest.json` tells LYBO Studio which version is current on each
update channel (`stable`, `preview`). The LYBO Studio release workflow updates it.

LYBO Studio downloads from here: it installs the `lybo` runtime from the newest
`v*` release with a binary for the computer, and **New App → LYBO Edge Shell**
uses the newest `shell-v*` release.

## Licence

The LyboAI Edge Runtime, LYBO Studio and the LYBO Edge Shell are licensed under
the LYBO OS Commercial Licence: free for evaluation and development, a paid
production licence to ship. See https://lyboai.app/legal. LYBO Studio's
desktop app is built from Code - OSS (MIT).

## Notebooks

`notebooks/lyboai_quickstart.ipynb`: the Colab quickstart.
