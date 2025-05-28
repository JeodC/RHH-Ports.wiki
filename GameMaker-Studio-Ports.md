# PortMaster: Running GameMaker Games on Linux ARM/ARM64

## Overview
PortMaster enables GameMaker engine games to run on Linux ARM/ARM64 (armhf/aarch64) platforms using [Gmloader-next](https://github.com/PortsMaster/gmloader-next), an open-source translation layer. Gmloader-next converts Android function calls from GameMaker’s `libyoyo.so` runtime to Linux equivalents, allowing games to operate seamlessly on Linux devices. Users must provide their own legally obtained game files (`data.win`, `game.unx`, or APK), which are combined with a `.port` file to create a minimal, Linux-specific runtime environment. These `.port` files are not Android APKs and will not run on Android devices.

PortMaster and Gmloader-next are community-driven projects aimed at expanding GameMaker’s reach to Linux, aligning with YoYo Games’ support for indie developers and accessibility.

## Gmloader-Next
[Gmloader-next](https://github.com/PortsMaster/gmloader-next), developed by JohnnyOnFlame as a successor to [droidports](https://github.com/JohnnyonFlame/droidports), is a free, open-source tool. It performs the following key functions:

- **Fake Java Virtual Machine (JVM)**: Creates a JVM environment to emulate Android’s JNI-based functionality, allowing GameMaker’s `libyoyo.so` to run on Linux.
- **Library Loading**: Loads shared libraries (e.g., `libm.so`, `libc++_shared.so`, `libyoyo.so`) from user-provided APKs or `.port` files using SDL2 for graphics, audio, and input.
- **Patching and Stubbing**: Applies patches to handle platform differences, such as input, gamepad, audio, and missing functions (e.g., Steam API, Windows-only `game_change`).
- **Game Loop Management**: Uses SDL2 to manage rendering (OpenGL ES 2.0), input, and audio, ensuring smooth gameplay.

### Patches and Stubs
Gmloader-next includes patches to ensure compatibility:

- **Steam Stubs**: Android `libyoyo.so` runtimes lack Steamworks API functions, causing crashes in Steam-integrated games (e.g., from Windows). Gmloader-next stubs these functions to return “Steam not initialized” or “not ready,” preventing crashes while respecting Steam DRM. For example, a stub might return `0` for `steam_is_initialized()` to trigger DRM checks, ensuring games exit if Steam is required.
- **game_change Hook**: Some games expect the Windows-only `game_change` function, absent in Android runtimes. Gmloader-next intercepts these calls with a custom implementation to maintain compatibility, preventing crashes on Linux.
- **Other Patches**: Adjust input, gamepad, mouse, audio (FMOD), and display settings to align with Linux, ensuring games run as expected.

These patches are developed using minimal analysis of `libyoyo.so` to understand function interfaces, with outputs kept confidential to respect YoYo Games’ intellectual property.

## .port Files
`.port` files are zip archives containing `lib/arm64-v8a/libyoyo.so` or `lib/armeabi-v7a/libyoyo.so`, tailored to specific GameMaker games. Unlike full Android APKs, they are stripped of Android components and designed solely for Linux compatibility via Gmloader-next. When launching a port, PortMaster’s patcher:

1. Checks for user-provided game data (`data.win`, `game.unx`, or APK) in a designated folder, as specified in the port’s readme.
2. Applies necessary patches (e.g., xdelta patches or audio compression).
3. Merges the game data into the `.port` file, creating a minimal runtime environment for Linux.

**Note**: `.port` files are not executable on Android devices and require user-provided, legally obtained game files to function.

## Legal and Ethical Considerations
PortMaster and Gmloader-next aim to operate in good faith, but we recognize legal complexities:

- **GameMaker Runtime License**: The [GameMaker Runtime License](https://gamemaker.io/en/legal/gamemaker-runtime-licence-free) allows runtimes to be distributed as an “integrated and inseparable” part of content. Our `.port` files target specific games, but distributing `libyoyo.so` may conflict with the EULA’s restrictions on redistribution and modification. We are searching for solutions while maintaining user accessibility.
- **Decompilation and Patching**: Gmloader-next analyzes `libyoyo.so` to understand function interfaces for interoperability, which may be permitted under U.S. DMCA Section 1201(f) and EU Software Directive Article 6. We use confidential, minimal analysis.
- **Steam Stubs**: Stubs respect Steam DRM by reporting “not initialized,” but their open-source nature risks modification. We monitor contributions to prevent circumvention.
- **User Responsibility**: Users must provide legally obtained game files. Sharing `libyoyo.so` or modifying Gmloader-next to bypass DRM is strictly prohibited and violates the EULA.

## Community Goals
PortMaster and Gmloader-next aim to:
- Expand GameMaker’s reach to Linux ARM/ARM64, supporting indie developers and players with a more accessible option that isn't limited to Raspberry Pi.
- Maintain transparency and ethical use, ensuring only licensed games are used.

## Disclaimers
- **Legal Use Only**: Gmloader-next is for legally obtained GameMaker games. Users must own the games and comply with the GameMaker EULA.
- **No DRM Circumvention**: Steam stubs and other patches respect DRM and do not bypass protections. Modifying Gmloader-next to enable circumvention is prohibited.