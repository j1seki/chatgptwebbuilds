# ezmpv

A small native Windows launcher for mpv, written in the Blood programming language.

## What it does

- Accepts an HLS / M3U8 stream URL and an optional subtitle URL.
- Lets you set the HTTP Origin and Referer headers independently.
- Starts with a predefined Chrome desktop User-Agent; the value remains editable.
- Launches mpv directly with argument-safe process spawning (no shell interpolation).
- Detaches mpv so the launcher stays responsive and can be closed.

## Run

1. Download and extract `ezmpv-windows-x64.zip` from the GitHub Actions artifact.
2. Install mpv and make sure `mpv.exe` is on PATH, or enter its full path in the app.
3. Run `ezmpv.exe`.
4. Enter the HLS URL and optional subtitle URL, adjust Origin / Referer if needed, then select **Open in mpv**.

The executable is a portable build of ezmpv. mpv itself is a separate dependency and is not bundled.

## Build from source

Requires Blood 0.0.30, LLVM/Clang, Visual Studio Build Tools and the Windows SDK.

```powershell
blood pkg lock
blood test
blood build ezmpv.main -o dist\ezmpv.exe
```

Blood is currently pre-alpha. The project pins the compiler version used by CI.
