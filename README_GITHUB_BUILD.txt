VK K FACT – OPEN WORLD V6.4 | GitHub Cloud APK Build

This project now includes .github/workflows/android-apk.yml.

BUILD FROM A PHONE (Chrome):
1. Sign in to GitHub and create a NEW repository. Keep it Private if preferred.
2. Extract this ZIP on your phone (for example with your file manager).
3. Upload the CONTENTS of the extracted VK_K_FACT_Android_Project_V6_4 folder to the repository root. IMPORTANT: include the hidden .github/workflows/android-apk.yml file. If your file manager hides .github, create the workflow file in GitHub using Add file > Create new file and name it exactly:
   .github/workflows/android-apk.yml
   Then paste the workflow contents from the ZIP.
4. Open the repository's Actions tab. Select “Build VK K FACT APK”.
5. Tap “Run workflow” (or wait for the first push build to finish).
6. Open the completed run, scroll to Artifacts, and download “VK-K-FACT-V6.4-debug-apk”.
7. Extract the downloaded artifact ZIP; install app-debug.apk on the Vivo Y17s.

BUILD REQUIREMENTS:
- GitHub Actions runner uses JDK 17, Android SDK Platform 35, Build Tools 35.0.0 and Gradle 8.9.
- This creates a DEBUG APK, not a Play Store release-signed APK.
- First launch needs internet because Three.js is loaded from jsDelivr CDN.
- The APK has not yet been tested on a physical Vivo Y17s. Install and test carefully; report any error screenshot.
