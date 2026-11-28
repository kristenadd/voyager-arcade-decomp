# Installing Star Trek: Voyager – The Arcade Game on Apple Vision Pro

A native port of the 2002 light-gun arcade game: the cabinet's three Linux programs are translated to arm64 C++ from your own copy at build time and run on a small native host, with the cabinet's hardware replaced. On Apple Vision Pro it plays in a floating window, aimed by looking and pinching, with a game controller, or with PlayStation VR2 Sense controllers as light guns.

## Requirements

- A Mac with Xcode 26 or later (for the visionOS 26 SDK; tested with Xcode 27.2), CMake 3.24 or later, Ninja (`brew install cmake ninja`) and Python 3
- Apple Vision Pro on visionOS 26.0 or later, in Developer Mode, paired with Xcode, with about 5 GB free
- A **paid** Apple Developer Program team, signed in to Xcode. The app needs the Extended Virtual Addressing and Increased Memory Limit entitlements (`src/platform/ios/VoyagerArcade.entitlements`), which a free personal team can't add
- Your own copy of the game folder, build e4 (see Game files)
- Optional: a game controller, or one or two PlayStation VR2 Sense controllers

## Game files

You need to supply your own game files, legally obtained from a copy you own. This repository contains none, and the translated code made from them is never committed.

- The game folder of build e4 (2 April 2004), about 4.8 GB, holding `trek`, `stvsnd` and `stvserv` at its top level with the rest of the game's data.
- `trek` must have the SHA-256 `d7b1d0068a27d44a478ecafb409b5a72a8baaa6360c22d79a28e2bb769ec0a51`. The app checks the whole folder against `manifests/voyager_e4.txt` when it starts.

## Build

Start from a checkout of this repository.

1. Translate your copy of the game. The first run installs Capstone 5.0.3 from PyPI into `build/pylib`:

   ```sh
   tools/prepare.sh "<game folder>"
   ```

2. Optionally, make the app icon from your copy's title screen (it's never committed either):

   ```sh
   python3 tools/make_icon.py "<game folder>"
   ```

3. Generate the Xcode project with your team ID and a bundle ID of your own (an App ID can only be registered by one team, so the default `local.voyagerarcade.ios` may already be taken):

   ```sh
   cmake --preset visionos-device -DVOY_IOS_TEAM=<team id> -DVOY_IOS_BUNDLE_ID=<your bundle id>
   ```

4. Build it:

   ```sh
   xcodebuild -project build/visionos-device/VoyagerArcade.xcodeproj -target VoyagerArcadeIOS -configuration RelWithDebInfo -allowProvisioningUpdates
   ```

   The app is `build/visionos-device/RelWithDebInfo-xros/VoyagerArcade.app`.

## Install on Apple Vision Pro

1. Find the headset's device id:

   ```sh
   xcrun devicectl list devices
   ```

2. Install the app:

   ```sh
   xcrun devicectl device install app --device <device id> build/visionos-device/RelWithDebInfo-xros/VoyagerArcade.app
   ```

3. Copy the game folder (4.8 GB) into the app over the cable, using the bundle ID from step 3 of Build:

   ```sh
   xcrun devicectl device copy to --device <device id> --domain-type appDataContainer --domain-identifier <your bundle id> --source "<game folder>" --destination Documents/Voyager
   ```

Reinstalling keeps the game files; deleting the app removes them.

## Controls and known issues

| Action | Eyes and hands | Game controller | PlayStation VR2 Sense |
|---|---|---|---|
| Shoot | look and pinch | right trigger or A | point at the picture and pull the trigger |
| Reload / remodulate | look at a black bar and pinch, or pinch with both hands | left trigger, B or right shoulder | grip, or point off the picture and pull the trigger |
| Start | START (right bar) | Menu | Cross or Square (or Options / Create) |
| Insert coin | | Options / View | Circle or Triangle |

- Each Sense controller is a light gun: the right-hand one is player 1, the left-hand one player 2. The crosshair follows where it points once you allow the accessory tracking permission the app asks for on first use (Settings, Privacy & Security, if you declined it). Untracked, aim with the thumbstick.
- The window keeps its 16:10 shape, with the 4:3 picture between black bars. It's a flat picture, not stereo 3D.
- Decompilation has only just begun; the game runs from the translated code.
