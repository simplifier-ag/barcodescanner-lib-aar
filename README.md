### Steps to build a new .aar (16KB Page Size Compliant)

This library has been updated to comply with Google Play's 16KB page size requirement (effective November 1st, 2025 for apps targeting Android 15+).

#### Prerequisites
 * JDK 11 or higher
 * Clone this repo
 * The Gradle wrapper will automatically download Gradle 8.11.1

#### Building the 16KB-Compliant AAR

1. **Clone and navigate to the repository:**
   ```bash
   git clone <repository-url>
   cd barcodescanner-lib-aar
   ```

2. **Clean previous builds:**
   ```bash
   ./gradlew clean
   ```

3. **Build the library:**
   ```bash
   ./gradlew :barcodescanner:build
   ```

4. **Locate the generated AAR files:**
   The build will generate two files in `barcodescanner/build/outputs/aar/`:
   - `barcodescanner-debug.aar` (~1.0MB)
   - `barcodescanner-release.aar` (~1.0MB)

   Use the **release** version for production.

#### What Makes This Build 16KB Compliant?

The library now uses:
- **Android Gradle Plugin 8.7.3** - Automatically enables 16KB alignment for native libraries
- **Gradle 8.11.1** - Required for AGP 8.7.3 compatibility
- **Android SDK 35** (compileSdk and targetSdk) - Supports Android 15
- **AndroidX libraries** - Migrated from deprecated Support Library
- **Proper JNI packaging** - Configured for optimal library alignment

#### Verification

Apps using this library can verify 16KB compliance by:
1. Testing on Android Studio's 16KB emulator (available in SDK Manager for arm64 and x86_64)
2. Uploading to Google Play Console and checking the pre-launch report
3. Using Android Studio 2025.1.3+ for accurate compatibility feedback

#### Updating ZXing Source (Advanced)

If you need to update to a newer ZXing version (current version is: https://github.com/zxing/zxing/releases/tag/BS-4.7.6):
 * Open the project in Android Studio
 * Update source files as needed:
   - Copy all files from `core`
   - From the `android` folder grab the src/.../android folder and paste that to the appropriate package
   - Same for `android-core`
   - Note that R.java is generated when building and is supposed to be in build/generated/source/r/debug/barcodescanner/xservices/nl/barcodescanner/R
   - **IMPORTANT:** Re-add the 'flip camera' feature and the 'portrait scan' feature (custom additions)
   - **IMPORTANT:** Make sure no `app_name` tag is active in the `res/values*/string.xml` files
   - **IMPORTANT:** Use AndroidX imports (not android.support.*) - see CaptureActivity.java for examples
 * Clean barcodescanner > build > outputs (via Finder/Explorer)
 * Open the Gradle toolwindow and run barcodescanner > Tasks > other > build
 * The (release) .aar will be generated in barcodescanner > build > outputs
 * Commit and push any changes made!dd

### The generated .aar is used in
* [NativeScript BarcodeScanner Plugin](https://github.com/EddyVerbruggen/nativescript-barcodescanner/)
* [Cordova BarcodeScanner Plugin](https://github.com/Telerik-Verified-Plugins/BarcodeScanner/)
