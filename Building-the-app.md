# Requirements:

## The Android Studio way
- Android Studio Koala
- Android Gradle Plugin 8.5.1
- Git
- An Android device or Android Emulator
## The GitHub.dev way (for those without a PC)
- A web browser
- An Android device or Android Emulator

# Building

## Android Studio way

### Setting up

- Clone the repository:
```
git clone https://github.com/BeboKhouja/PCSimulatorSaveEditorAndroidPort.git
```

- Initialize the submodules:
```
git submodule init
```

### Building

- Open Android Studio.
- Make sure the Android Gradle Plugin version is at version 8.5.1.
- Wait for the files to index and for Gradle to finish doing its work.
After that, you can either:
#### Run it on your device
Select the device at the top, then click the Play button. Wait as it will build.
#### Generate an APK
- Go into Build > Generate Signed App Bundle / APK...
- Select APK, then click Next.
- Create a new key if not done already.
- Enter the key alias, password, keystore password.
- Click next.
- Select debug or release, then click Create.

## GitHub.dev way

- Fork this repository.
- Go into ./github/workflows/main.yml, and remove the Discord notify and send file jobs.
- In the build job, remove ZipAlign & Sign Release, and modify the Build dev apk to run:
```
gradle assembleDebug --stacktrace
```
- Press the > key to open GitHub.dev
- Change a file, then commit.
- Wait up to 10 minutes, then go into the actions tab of the forked repository.
- Click a workflow run.
- Scroll down, then click dev-artifacts to download it.
- Install the apk like usual.