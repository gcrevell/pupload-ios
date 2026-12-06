# Pupload for iOS

The iPhone and iPad app for [Pupload](https://github.com/gcrevell/pupload-server), which backs up your iCloud photos to your own server. For now it connects to your server: the Setup page checks the server's address and signs in with your username and password, and once you confirm the server, Pupload shows that it's signed in. Backing up photos comes later.

<img src="docs/setup.png" width="250" alt="Pupload's Setup page on an iPhone 18 Pro Max, with an empty Address field and the Check server button turned off">

## Requirements

- Xcode 27 or later
- An iPhone or iPad on iOS 27 or later
- An Apple ID signed in to Xcode. A free Personal Team is enough.

## Install on your iPhone

1. Open `Pupload.xcodeproj` in Xcode.
2. Select the **Pupload** target, open **Signing & Capabilities**, and pick your team under **Team**. If Xcode says the bundle ID is taken, change `com.pupload.Pupload` to something unique.
3. Connect your iPhone with a cable, or pair it over Wi-Fi in **Window › Devices and Simulators**, and select it as the run destination.
4. Press **⌘R**. The first time, iOS asks you to turn on **Developer Mode** (Settings › Privacy & Security › Developer Mode) and restart.

## Build and test a change

Build for the simulator from the command line:

```sh
xcodebuild -project Pupload.xcodeproj -scheme Pupload \
  -destination 'generic/platform=iOS Simulator' build
```

The build should finish with no warnings. Run the unit tests on a simulator:

```sh
xcodebuild -project Pupload.xcodeproj -scheme Pupload \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro Max' test
```

Then run the app from Xcode on an iPhone and an iPad simulator, and check that each screen you changed looks right on both. What only a real phone shows (App Transport Security, the Local Network prompt, the Camera app) is checked by hand.
