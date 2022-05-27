## Prerequisites

The Half-Life Unified SDK is currently available only on Windows. The system requirements are mostly the same as Half-Life itself, but you will need Windows 7 or newer to run it.

## Installing Half-Life Unified SDK

TODO: Bundle the redist with new releases.

1. Install the Visual Studio 2019 re-distributable. You can find it [[here|https://support.microsoft.com/en-us/topic/the-latest-supported-visual-c-downloads-2647da03-1eea-4433-9aff-95f26a218cc0]]. Make sure to install the x86 version. The re-distributable for 2019 is also used for several other versions, this should be noted on the download page.

2. Download the latest version from the [[Releases|https://github.com/SamVanheer/halflife-unified-sdk/releases]] page.

3. Extract the archive to your Half-Life directory. It should place a directory called `hlu` in the `Half-Life` directory.

4. Run the [[Installer|Tool-Installer]] tool:
```bat
cd "path/to/Half-Life/directory"
dotnet "hlu/tools/HalfLife.UnifiedSdk.Installer.dll" --mod-directory hlu
```

5. Restart Steam so the game is added to the list of games.

## Running the game

You can run the game by either running it through Steam or by launching Half-Life with the command-line parameter `-game hlu`.