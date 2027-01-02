# ezmpv

A small native Windows launcher for mpv, written in the Blood programming language.

## What it does

- Accepts an HLS / M3U8 stream URL and an optional subtitle URL.
- Lets you set the HTTP Origin and Referer headers independently.
- Starts with a predefined, editable Chrome desktop User-Agent.
- Launches mpv directly with argument-safe process spawning (no shell interpolation).
- Uses the Windows GUI subsystem: launching ezmpv does not open a console window.
- Detaches mpv and discards inherited standard streams, so no terminal is left behind.
- Embeds an application icon and Windows file-version metadata.

## Download

The latest build from the `ezmpv` branch is published as a GitHub prerelease:

[ezmpv latest Windows x64 release](https://github.com/j1seki/chatgptwebbuilds/releases/tag/ezmpv-latest)

Download `ezmpv-windows-x64.zip`, extract it, and run `ezmpv.exe`.

## Run

1. Install mpv and make sure `mpv.exe` is on PATH, or enter its full path in the app.
2. Run `ezmpv.exe` (no console window should appear).
3. Enter the HLS URL and optional subtitle URL, adjust Origin / Referer if needed, then select **Open in mpv**.

The ezmpv executable is portable. mpv itself remains a separate dependency and is not bundled.

## Build from source

Requires Blood 0.0.30, LLVM/Clang, Visual Studio Build Tools and the Windows SDK.

```powershell
blood pkg lock
blood check
blood test
blood build --release --lto thin --opt 3 ezmpv.main -o dist\ezmpv.exe
```

The release build uses optimization level 3 and ThinLTO. The Windows executable is linked with the GUI subsystem, embeds `ezmpv.ico`, and does not require a console window.
