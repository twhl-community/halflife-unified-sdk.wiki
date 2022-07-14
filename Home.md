# **Note**: The Unified SDK is still in development and not ready for use beyond pre-alpha testing and feedback. Do not attempt to use it to make a mod!

The [[Half-Life Unified SDK|https://github.com/SamVanheer/halflife-unified-sdk]] is a project that provides an updated version of the Half-Life SDK, with full support for the expansion packs Opposing Force and Blue Shift as well as new features.

## Purpose

The SDK provides a CMake-based project structure with support for Visual Studio 2019 and 2022 on Windows and GCC 11 on Linux, as well as many bug fixes and improvements. Opposing Force and Blue Shift features have been integrated with code refactored to reduce the amount of code duplication.

The goal of the Unified SDK is to allow modders to make mods based on these games, while providing bug fixes that could be applied to the official games as well in addition to bug fixes that would be a breaking change. A mod installation is also provided to allow players to play these games with all bug fixes applied.

## Development process

This project uses terms commonly used in software and game development to label development builds. See this article for more information about the stages that a game's development goes through: https://en.wikipedia.org/wiki/Video_game_development#Milestones

The current milestone is listed in the title of a release and is also visible in-game in the project info overlay.

The repository currently contains a pre-alpha version in the master branch. This is because there is no stable version yet. Once version 1.0.0 has been released the master branch will contain stable releases and a development branch will be created to track the development version.

> **Note for modders**
> Pre-alpha builds are not ready to be used to develop mods. Features are still being developed and are unfinished and buggy.

> **Note for players and testers**
> During pre-alpha development testing is limited to individual features if they are noted to be ready for this.

## Requirements

Only the latest Steam version of Half-Life is supported. For the Opposing Force and Blue Shift campaigns and multiplayer you will need to own the games and have them installed to use their maps. All other assets are permitted by Valve to be used in mods and are included in the mod installation.

The system requirements are mostly the same as Half-Life itself, but for Windows users you will need Windows 7 or newer to run it.

The Half-Life Unified SDK mod installation is currently available only on Windows.

## What isn't supported

Backwards compatibility with WON and older versions of Steam Half-Life is not supported. Xash isn't supported. You cannot use the Unified SDK's client to play on vanilla servers, you also cannot use vanilla clients to play on Unified SDK servers.

Placing Unified SDK game dlls in vanilla installations is not supported.

Metamod and AMXMod are not supported. The changes made to the source code render it incompatible with various parts of their hooking systems.

## Installing the mod

See [[Installation instructions|Installation-instructions]]

## Getting started with the Unified SDK

See [[Getting started with the Unified SDK|Getting-started-with-the-Unified-SDK]]

## Deathmatch Classic and Ricochet

The source code for Deathmatch Classic and Ricochet is in the original Half-Life SDK. The purpose of this SDK is to provide updated versions only for Half-Life and its expansion packs, so the source code for these mods has been removed.

Since the vanilla versions don't compile under newer versions of Visual Studio separate repositories have been made that provide the same updates to make them compile:
* https://github.com/SamVanheer/dmc-updated
* https://github.com/SamVanheer/ricochet-updated

Unlike the Unified SDK these only provide basic fixes. No further development and support will be provided.