# JESSICA AI — Phase 1 থেকে 8 Source Project

**Package:** `com.jessica.aiassistant`  
**Language:** Kotlin  
**Architecture:** MVVM foundation  
**Voice target:** Cute, friendly female voice (Gemini Live voice preset Aoede)  
**Minimum Android:** API 26

## এই ZIP-এ কী আছে

1. **Phase 1 — AI Voice & Chat:** Gemini Live WebSocket client, audio engine, chat UI ও ViewModel (আগের Phase 1 source অন্তর্ভুক্ত)।
2. **Phase 2 — Phone Controls:** অ্যাপ খোলা, Settings, alarm intent, YouTube search।
3. **Phase 3 — SMS & Calls:** SMS composer ও Dialer খোলার আগে confirmation gate। অ্যাপ নিজে থেকে SMS পাঠায় বা কল করে না।
4. **Phase 4 — Foreground Agent:** দৃশ্যমান notification-সহ foreground service foundation। অ্যাপ চালু/বন্ধ করার user control প্রয়োজন।
5. **Phase 5 — Memory & Automation:** Room database memory এবং WorkManager reminder scheduling foundation।
6. **Phase 6 — AI App Builder:** নিরাপদ starter Kotlin Activity source generator। ডিভাইসে generated code compile/run/install করে না।
7. **Phase 7 — Extensible Tools:** explicit allow-list registry; arbitrary script, shell, reflection বা eval চালায় না।
8. **Phase 8 — Vision/Research/Remote PC/Smart Home/Driving/Study:** camera permission policy, search URL helper, mode profiles, secure remote-PC config contract এবং smart-home command validation foundation।

## গুরুত্বপূর্ণ: “সব Phase-এর source” বনাম “সব integration চালু”

এই ZIP-এ ৮টি Phase-এর source foundation ও module structure আছে। সব বাহ্যিক integration স্বয়ংক্রিয়ভাবে কাজ করার মতো credentials/server/provider এতে নেই। বিশেষ করে:
- Camera vision-এর জন্য CameraX preview/analyzer screen ও Gemini image request wiring আরও করতে হবে।
- Remote PC-এর জন্য paired PC agent/server, authenticated protocol এবং encryption setup দরকার।
- Smart home-এর জন্য Matter/Home Assistant account/device integration দরকার।
- SMS/Call final action-এ Android-এর system composer/dialer ব্যবহার করা হয়েছে, যাতে user নিজে Send/Call চাপেন।
- Background microphone সব Android version/device-এ সীমাহীনভাবে চালানো যায় না; Android permission ও foreground-service policy মানতে হবে।
- App Builder source তৈরি করে; APK build-এর জন্য আলাদা trusted build environment দরকার।
- Gemini API key APK-তে রাখলে reverse engineering করে পাওয়া সম্ভব। Public release-এর আগে backend proxy ব্যবহার করুন।

## API key setup

`local.properties.example` কপি করে `local.properties` বানান এবং আপনার Gemini API key দিন। API key কখনো GitHub/public ZIP-এ commit করবেন না।

## Build setup

ZIP-এ wrapper properties আছে, কিন্তু wrapper executable/JAR নাও থাকতে পারে। Gradle 8.13 ইনস্টল থাকা পরিবেশে project root-এ চালান:

```bash
gradle wrapper --gradle-version 8.13
./gradlew assembleDebug
```

### ফোনে build

Android Studio হলো desktop IDE। শুধু Android ফোনে build করতে চাইলে Termux-এ JDK 17, Gradle 8.13, Android SDK platform 35 ও build-tools ইনস্টল/কনফিগার করতে হবে। Termux-এর SDK path ও `local.properties` আলাদা করে সেট করতে হবে। ফোনের RAM/storage অনুযায়ী build ব্যর্থ হতে পারে।

## Build status

এই ZIP তৈরি করা হয়েছে, কিন্তু এখানে Android Gradle build চালিয়ে compile/test করা হয়নি। তাই এটিকে **development source bundle** হিসেবে ধরুন, verified release APK নয়। প্রথমে Android Studio/Termux-এ sync/build করে compiler error থাকলে ঠিক করতে হবে।
