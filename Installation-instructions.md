## Prerequisites

The Half-Life Unified SDK is currently available only on Windows. The system requirements are mostly the same as Half-Life itself, but you will need Windows 7 or newer to run it.

## Installing Half-Life Unified SDK

1. Download the latest version from the [[Releases|https://github.com/SamVanheer/halflife-unified-sdk/releases]] page.

2. Extract the archive to your Half-Life directory. It should place a directory called `hlu` in the `Half-Life` directory.

3. Install the Visual Studio 2019 re-distributable. You can find it in the `hlu/redist` directory.

4. Run the [[Installer|Tool-Installer]] tool:
```bat
cd "path/to/Half-Life/directory"
dotnet "hlu/tools/HalfLife.UnifiedSdk.Installer.dll" --mod-directory hlu
```

5. Restart Steam so the game is added to the list of games.

## Running the game

You can run the game by either running it through Steam or by launching Half-Life with the command-line parameter `-game hlu`.