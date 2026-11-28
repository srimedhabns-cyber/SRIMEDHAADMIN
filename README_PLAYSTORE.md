# Sri Medha Connect — Android Studio Project for Google Play Store

## Steps to Build Your Play Store `.aab` File
1. Install **Android Studio** on your Windows or Mac computer.
2. Unzip this folder and click **Open** in Android Studio to open `sri_medha_android`.
3. Wait for Gradle sync to finish, then go to **Build → Generate Signed Bundle / APK → Android App Bundle** (`release`).
4. Create a new Keystore (keep the `.jks` file and password safe for future updates!) and build `app-release.aab`.
5. Upload `app-release.aab` to **Google Play Console** (`https://play.google.com/console/`) under **Production**, add your Privacy Policy URL (`https://srimedhane.netlify.app/privacy.html`), and submit for review.
