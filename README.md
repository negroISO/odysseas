# Odysseas

Source and build scripts for running Super Mario Odyssey for Nintendo Switch through nxnative on Apple hardware. The project name is a parody. This is an independent compatibility project with no publisher affiliation. Each build uses a copy of the game and console inputs you provide locally.

## Downloads

Open [Odysseas source preview 2](https://github.com/negroISO/odysseas/releases/tag/v0.1.0-preview.2) and choose **Source code (zip)** or **Source code (tar.gz)** under **Assets**. The archive includes the iOS and visionOS build recipes. Follow the [build instructions](#build) to create and sign the app locally.

[All prereleases](https://github.com/negroISO/odysseas/releases)

## Support and verification

The Vision Pro work was tested with **1.3.0**, package `v262144`. The native app has a resizable window, DualSense controls, audio route diagnostics, and an optional return to the launcher when closing the game window.

- **Gameplay stereo (experimental)** creates separate eye images from gameplay depth. Handheld was verified on Vision Pro. The 1600 × 900 docked stereo path passed the simulator check. A Mac shader fixture measured 0.33 ms before and 0.08 ms after replacing integer shifts with subpixel sampling. The headset’s docked pacing and ground shimmer still need live verification.
- **Built-in VR** can open an immersive space for Odyssey’s own Labo mode, which already supplies separate eye images. The theater disables in-game look-around. Playable-level head tracking, color, and perceived resolution still need live verification. The live gameplay stereo toggle is separate.

## Frame-time evidence

The build includes a pipeline prewarm list for update 1.3.0. It covers startup and a short handheld Cascade Kingdom route. The host prepares the listed pipelines before the first frame and can still compile newly encountered pipelines during play. This path was exercised on iPhone.

Wired iPhone comparison using update 1.3.0 and a stationary Cap Kingdom scene. The older signed build and the updated build both used roughly 120 Hz display ticks in the matched runs. The later build showed steadier delivery in this scene. The third row shows the same later build with a 60 Hz request. These figures describe iPhone presentation. Vision Pro stereo timing needs a separate physical-headset run.

| Run | Average FPS | Frame time p99 | On-screen p99 | Uneven intervals |
| --- | ---: | ---: | ---: | ---: |
| Older signed build | 59.86 | 21.20 ms | 25.00 ms | 217 / 1,200 |
| Updated build, matched 120 Hz | 60.00 | 18.08 ms | 16.67 ms | 0 / 1,200 |
| Updated build, 60 Hz request | 60.00 | 18.19 ms | 16.67 ms | 0 / 1,200 |

Frame time measures the game frame interval. On-screen time measures how long a presented frame stayed visible. P99 is the 99th percentile. Uneven intervals differ from the target cadence by more than 1 ms. `NA` marks a missing observation in the TSV.

[Sampled frame timings](benchmarks/frame-timing.tsv) · [Runtime log excerpts](benchmarks/runtime-excerpts.txt)

## Build

Use an Apple silicon Mac, Xcode with the iOS SDK and Metal Toolchain, Python 3.12 or newer, and the .NET 10 SDK. Install the visionOS SDK in Xcode if building for Vision Pro. The builds here use the Xcode 27.2 toolchain. The wrapper rebuilds the translator from source and records the local tools in a fresh compatibility stamp.

```sh
xcodebuild -downloadComponent MetalToolchain
brew install xcodegen zstd glslang
brew install --cask dotnet-sdk
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install lz4 'capstone>=5,<6' fonttools nsz zbic \
  "backports.zstd; python_version < '3.14'"
```

Put your base game and its `v262144` update outside this repository. Supply the path to your own `prod.keys` file. Keep extracted files, shader dumps, and app packages on a local drive with enough space.

```sh
python3 port.py prepare
python3 port.py build ios "$HOME/Games/odysseas" "$HOME/keys/prod.keys"
python3 port.py build mac "$HOME/Games/odysseas" "$HOME/keys/prod.keys"
```

The iOS command produces an unsigned IPA. `--prepare-xcode` on the iOS build generates an editable Xcode project. Use your own development signing for device installation. Increased Memory Limit requires a provisioning profile that authorizes it. The launcher reports memory headroom for the running process. The OS manages the actual limit.

For the native Vision Pro project, use a bundle ID owned by your team if you intend to sign it.

```sh
python3 port.py build visionos "$HOME/Games/odysseas" "$HOME/keys/prod.keys" \
  --bundle-id org.example.odysseas
```

Open the generated `xcode-xros/DmIOS.xcodeproj` path printed by the builder. Choose the visionOS device destination and sign through Xcode with your own team for installation. Metal 4 guest replay requires a physical headset.

## Project dependencies

- [nxnative](https://github.com/seedds/nxnative/tree/7f50222003e4270e3655d4f798e85744d390edf0) is the pinned execution host, NSO rewriting tool, and NVN-on-Metal renderer. `port.py prepare` fetches it into `.work/` and applies the source overlay.
- Upstream credits [d2r-mobile](https://github.com/jhaizhou-ops/d2r-mobile) for the native host approach, [Ryujinx](https://github.com/seedds/nxnative/tree/7f50222003e4270e3655d4f798e85744d390edf0/dm/third_party/ryujinx) for shader translation, [LibHac](https://github.com/Thealexbarney/LibHac) for container tooling, and [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross) and [glslang](https://github.com/KhronosGroup/glslang) for shader conversion. The upstream checkout retains [its component licenses](https://github.com/seedds/nxnative/blob/7f50222003e4270e3655d4f798e85744d390edf0/dm/third_party/README.md).
- **Performance Lab** is the optional local companion app. The receiver uses the version 2 gaming profile contract at `nxnative-0100000000010000://profile` on iOS and `nxnative-0100000000010000-vision://profile` on visionOS. Balanced requests handheld/60 Hz, Performance requests handheld/up to 120 Hz, and Quality requests docked/60 Hz. The app shows the active preset and honors its screen-awake setting. Profiles received during play apply the next time you press Play. The companion is a separate project and the game can build without it.

The overlay follows the [MIT license](LICENSE). Third-party components retain their own licenses. Copyright in each game and its assets belongs to their respective owners.
