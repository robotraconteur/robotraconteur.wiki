Robot Raconteur can be built and used for iOS. The library is a C++ library, which requires some adapting to work with a modern Swift iOS project. See https://anuragajwani.medium.com/how-to-consume-c-code-in-swift-b4d64a04e989 for a blog post on how to use Objective-C++ to interop with C++ code when developing a Swift application. Other than the need to adapt to Swift, Robot Raconteur otherwise runs normally.

## Building

Utility scripts are available to build a iOS framework. Run the following commands:

```
git clone https://github.com/robotraconteur/robotraconteur.git
cd robotraconteur
python3 ./packaging/scripts/build_ios_xcframework.py
```

This will build a framework in `<repo_root>/build_xcframework/robotraconteur.xcframework`. 

## Add to Xcode Project

The Robot Raconteur framework can be added to iOS projects on the "Targets" -> "Link Binary With Libraries" tab of the project configuration page. Click the "+" under "Link Binary With Libraries", click "Add Other" -> "Add Files", and select the `robotraconteur.xcframework`. This will add the Robot Raconteur library, includes, and dependencies to the project.

## Configure iOS Simulator

The iOS simulator on Apple Silicon devices will attempt to run in arm64 mode. The vcpkg based dependencies do not build properly for arm64 for the simulator, so the simulator must be configured to run in x86_64 mode. On the settings page, select "Project", and look at "Build Settings". Under "Architectures", there should be "Debug" and "Release". Click the "+" symbol, and add "Any iOS Simulator SDK" and set the value to "x86_64" for both "Debug" and "Release". See https://blog.sudeium.com/2021/06/18/build-for-x86-simulator-on-apple-silicon-macs/ for a blog post on configuring the simulator architecture.

## iOS Multicast Permissions

Robot Raconteur uses IPv4 and IPv6 multicast for discovery. It does not use ddns, for historical and performance reasons. (Robot Raconteur discovery is more aggressive than ddns). For this reason, the `com.apple.developer.networking.multicast` permission is required. This permission requires special review by Apple to be given. The reason is that multicast snooping has been used by spyware to monitor the local network. In most cases it should be relatively easy to get permission for a robotics application since local network access is obviously necessary. See
https://developer.apple.com/documentation/bundleresources/entitlements/com_apple_developer_networking_multicast

## Example

See https://github.com/johnwason/RobotRaconteur_iOS_Test2 for a very rough example of using Robot Raconteur with iOS
