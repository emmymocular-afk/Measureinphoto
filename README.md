# Measureinphoto

Measureinphoto is an Android app for estimating distances and dimensions from a photograph. It uses a known reference length in the image to calibrate measurements, so it works for objects that are photographed at a consistent angle and scale.

## What you need

- An Android device or emulator
- A photo containing the object you want to measure
- One known measurement in the photo, such as a ruler, tape measure, or object with a fixed length

## Use the app

1. Open Measureinphoto.
2. Choose a photo from your device or take a new photo.
3. Set the reference scale:
   - Mark the start and end points of a known-length reference in the photo.
   - Enter the real length of that reference and choose the unit (for example, centimeters or inches).
4. Mark the two points for the distance you want to measure.
5. Review the calculated length.
6. Repeat from step 4 to measure another distance in the same photo.

For the most accurate result, keep the reference and the object in the same plane, use clear straight edges, and mark points directly on the same scale as the object.

## Build and run from source

### Prerequisites

- Android Studio or an Android SDK installation
- JDK 17 or newer
- Android SDK Platform 35 or the platform version configured for the project

### Android Studio

1. Clone the repository:

   ```bash
   git clone https://github.com/emmymocular-afk/Measureinphoto.git
   cd Measureinphoto
   ```

2. Open the project folder in Android Studio.
3. Create or update `local.properties` in the project root with the path to your Android SDK:

   ```properties
   sdk.dir=/absolute/path/to/your/Android/Sdk
   ```

   On macOS or Linux, this is commonly `~/Library/Android/sdk` or `~/Android/Sdk`. On Windows, use the SDK path with backslashes escaped or forward slashes, for example `C:\\Users\\YourName\\AppData\\Local\\Android\\Sdk`.
4. Allow Gradle to finish syncing.
5. Connect an Android device or start an emulator, then select **Run**.

### Command line

After adding or configuring the Android SDK in `local.properties`, run:

```bash
./gradlew assembleDebug
```

The debug APK will be created under `app/build/outputs/apk/debug/` after the Android app module is available.

> **Current repository status:** this repository currently contains the Gradle wrapper and Android project configuration, but the `app/` module has not been added to the `main` branch yet. The app cannot be installed or built until the module and its source files are added.

## Troubleshooting

- **Gradle cannot find the Android SDK:** set `sdk.dir` in `local.properties` or configure the SDK location in Android Studio.
- **The project is missing `app/`:** the app module is not present in the current repository state. It must be restored or added before the project can build.
- **A measurement looks incorrect:** verify that the reference length is correct and that the reference and target are in the same plane in the photo.
- **Android Studio prompts for an SDK platform:** install the requested Android SDK Platform and Accept its license through the SDK Manager.

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
