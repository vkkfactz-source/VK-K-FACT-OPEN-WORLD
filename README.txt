VK K FACT – OPEN WORLD V6.4

V6.4 is an incremental mobile stability update based on the supplied V6.3 project.

CHANGES
- Added a pause/resume overlay and button.
- Added a lightweight FPS/device indicator.
- Reduced mobile pixel ratio to 0.85 and disabled real-time shadows on mobile to reduce GPU load.
- Updated Android version metadata to 6.4 (versionCode 64).
- Retains the V6.3 character, NPCs, day/night, car/bike prototype and gem mission.

KNOWN LIMITATIONS
- Three.js is still loaded from jsDelivr at runtime; internet is required.
- This is an Android Studio project, not a compiled APK.
- No physical-device test has been performed. Test on Vivo Y17s.
- FPS indicator reports browser frame rate; it is not a performance certification.
- Map, vehicle physics, NPC behavior and graphics remain prototype-level.

BUILD
1. Open this folder in Android Studio.
2. Install Android SDK Platform 35 and sync Gradle.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Output: app/build/outputs/apk/debug/app-debug.apk
