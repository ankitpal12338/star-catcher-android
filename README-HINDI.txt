STAR CATCHER - ANDROID PROJECT

Is project mein aapki Star Catcher HTML5 game ko Android app ke andar offline WebView se chalaya gaya hai.

APP DETAILS
- App name: Star Catcher
- Package ID: com.ankitpal.starcatcher
- Orientation: Portrait
- Minimum Android: Android 6.0 (API 23)
- JavaScript aur LocalStorage enabled
- Game file: app/src/main/assets/index.html

IMPORTANT
Yeh Android Studio project source hai, ready-to-install APK ya Play Store-signed AAB nahi.
Is environment mein Android SDK/build tools aur aapki private Play upload key available nahi hai, isliye yahan signed APK/AAB banana mumkin nahi tha.

BUILD KARNE KA TAREEQA (COMPUTER PAR)
1. Android Studio install karein.
2. Is ZIP ko extract karein.
3. Android Studio mein extracted StarCatcherAndroid folder open karein.
4. Gradle sync complete hone dein (JDK 17 aur Android SDK 36 install hona chahiye).
5. Build > Build Bundle(s) / APK(s) > Build APK(s) se installable debug APK banayein.
6. Play Store ke liye Build > Generate Signed Bundle / APK chunein, Android App Bundle (AAB) select karein.
7. Apni private upload keystore banayein aur password surakshit rakhein. AAB ko us key se sign karein.
8. Google Play Console mein app create karke signed AAB upload karein, listing/policy forms complete karein.

GITHUB ACTIONS OPTION
Is project mein .github/workflows/android-build.yml diya hai. GitHub par repository upload karne ke baad Actions tab se workflow run karke debug APK aur unsigned AAB artifacts mil sakte hain. Unsigned AAB Play Store par upload nahi kiya ja sakta; ise apni private upload key se sign karna hoga.

PLAY STORE NOTE
Google Play publication ke liye signed AAB, Play Console account, app icon/screenshots/store listing, content rating, data safety aur current target API requirements poore karne honge. Approval guaranteed nahi hai.
