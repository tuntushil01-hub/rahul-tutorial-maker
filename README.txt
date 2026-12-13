Rahul Tutorial Maker - Android অ্যাপ প্রজেক্ট
=============================================

উপায় ১: GitHub দিয়ে (কম্পিউটার লাগবে না)
- এই ফোল্ডারের সবকিছু একটা GitHub রিপোজিটরিতে রাখো (.github ফোল্ডারসহ)।
- GitHub নিজে থেকেই APK বানাবে (Actions ট্যাবে দেখা যাবে, ৫-১০ মিনিট লাগে)।
- APK পাবে রিপোজিটরির "Releases" অংশে: Rahul-Tutorial-Maker.apk

উপায় ২: কম্পিউটারে Android Studio দিয়ে
- Android Studio খোলো → Open → এই ফোল্ডারটা বেছে নাও।
- Gradle sync শেষ হলে: Build → Build App Bundle(s) / APK(s) → Build APK(s)
- APK পাবে: app/build/outputs/apk/debug/app-debug.apk

টুলের পেজ: app/src/main/assets/index.html
এটা বদলালে নতুন APK বানাতে হবে।
