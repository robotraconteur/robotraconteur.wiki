Robot Raconteur is available for Android x86, x64, armhf, and arm64. An `aar` package RobotRaconteurCoreAndroid-{version}.aar is available attached to releases. The aar contains the Java jar file and the native library required to use Robot Raconteur.

## Installation

The RobotRaconteurCoreAndroid-{version}.aar file can be downloaded and added to an Android Studio project as a dependency. See https://stackoverflow.com/questions/16682847/how-to-manually-include-external-aar-package-using-gradle-for-android for examples including aar files.

The Robot Raconteur Android package is built for Android platform `android-24`. 

## Building

Building the Robot Raconteur Android package is fairly complex. Most users should use the precompiled binary. See the `main.yml` job `build-android` for an example of how to build locally:

https://github.com/robotraconteur/robotraconteur/blob/master/.github/workflows/main.yml

## Usage

The Robot Raconteur Android package provides the normal Java library for use on Android. Apps may require permissions like `android.permission.INTERNET` and `android.permission.ACCESS_NETWORK_STATE`.

The Robot Raconteur library will call networking functions. Newer versions of Android enforce running these operations in background threads so it doesn't block the UI.
