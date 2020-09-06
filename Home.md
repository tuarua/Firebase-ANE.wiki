### Welcome to the Firebase-ANE wiki!

>N.B. You must use a **Mac** to build an **iOS** app using these ANEs. Windows is **NOT** supported.

### iOS

The latest version (0.14.0) is built against iOS 13.3 SDK and now working.
You must use a device with at least iOS 12.2 and set this as minimum version in you InfoAdditions

```
<key>MinimumOSVersion</key>
<string>12.2</string>
```

### Prerequisites

You will need

- AIR 33.1.1.217+
- Xcode 11.6
- [.Net Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/3.1)


#### Downloading Required Files

Using Terminal on Mac | Command Prompt on Windows

Check out the repo

```bash
git clone https://github.com/tuarua/Firebase-ANE.git
```

Change directory into the _example_ folder eg

```bash
cd /MyMac/dev/AIR/Firebase-ANE/example
```

Run the _"air-tools"_ command (You will need [.Net Core Runtime](https://dotnet.microsoft.com/download/dotnet-core/3.1) installed)

```bash
./air-tools install
```

If using Windows for Android use

```bash
air-tools.bat install
```

**NEW** This tool now: 

1. Downloads the Firebase ANEs and dependencies.
1. Applies all required Android Manifest, InfoAdditons and Entitlements to your app.xml. See air package.json


#### iOS: Packaging Frameworks Dependencies

The iOS FirebaseANEs are written in Swift. We need to package the Swift libraries (along with a couple of dynamic frameworks) with our AIR app

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/frameworks-package.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/frameworks-package.png)

To find out more about writing Swift based ANEs see [FreSwift](https://github.com/tuarua/Swift-IOS-ANE)

#### Modifications to AIR SDK

We need to patch some files in AIR SDK. 

- Copy the files from **AIRSDK_additions** into the corresponding folders in your AIRSDK.
- Create a file called _adt.cfg_ under _lib/_ with the following contents:

UncompressedExtensions=jpg,jpeg,tflite,lite,emd,pb,tfl,wav,mp3,mp4

#### AIR 32 & 33
This ANE is built against AIR 33 SDK. AIR 32 is no longer supported.

#### IDE Java Memory

If you are including many FirebaseANEs (or many ANEs in general) you may get Memory errors from ADT when compiling your app.
Ensure you are allocating a large enough JVM heap size:

For IntelliJ:

![https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/heap-size.png](https://raw.githubusercontent.com/wiki/tuarua/Firebase-ANE/images/heap-size.png)


For Flash Builder:

https://helpx.adobe.com/flash-builder/kb/sluggish-performance-out-memory-errors.html