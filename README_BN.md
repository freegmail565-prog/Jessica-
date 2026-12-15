# JESSICA AI — Phase 1

এই Android/Kotlin project-এ প্রথম ধাপের Gemini Live voice + text conversation interface আছে।

## অন্তর্ভুক্ত
- Kotlin Android app, MVVM-style ViewModel
- Gemini Live API WebSocket client
- বাংলা/ইংরেজি conversation instruction
- Cute female voice preset: Aoede
- AudioRecord input: 16 kHz mono PCM16
- AudioTrack output: 24 kHz mono PCM16
- Text chat এবং local conversation history
- Animated assistant orb
- Runtime microphone permission

## প্রয়োজন
- Android Studio
- JDK 17
- Android SDK Platform 35
- Gradle 8.13 (wrapper)
- Android 8.0+ ফোন
- Gemini API key এবং Live API access

## API key
1. Project root-এ `local.properties.example` কপি করে `local.properties` বানাও।
2. `sdk.dir`-এ Android SDK path বসাও।
3. `GEMINI_API_KEY=YOUR_GEMINI_API_KEY`-এর জায়গায় নিজের key দাও।
4. `local.properties` GitHub-এ upload করবে না।

**Security warning:** BuildConfig-এ key থাকলে APK থেকে key বের করা সম্ভব। এটি শুধু personal prototype-এর জন্য। Public release-এর আগে নিজস্ব backend proxy, quota, abuse protection ও key rotation ব্যবহার করো।

## Gradle Wrapper তৈরি
এই source ZIP-এ Gradle version configuration আছে; wrapper launcher/JAR আলাদা করে অন্তর্ভুক্ত করা হয়নি। প্রথমবার build করার আগে project root-এ Gradle 8.13 ইনস্টল/উপলব্ধ থাকলে চালাও:

```bash
gradle wrapper --gradle-version 8.13
```

এতে `gradlew`, `gradlew.bat` এবং `gradle/wrapper/gradle-wrapper.jar` তৈরি হবে।

## Android Studio build
1. ZIP Extract করো।
2. Android Studio → Open → `JESSICA_AI_Phase1` folder।
3. Gradle wrapper তৈরি না থাকলে উপরের command চালাও; তারপর Gradle Sync শেষ করো।
4. Gradle JDK হিসেবে JDK 17 নির্বাচন করো।
5. `local.properties` তৈরি করে SDK path ও API key দাও।
6. ফোনে USB debugging চালু করে Run চাপো।

Debug APK:
`app/build/outputs/apk/debug/app-debug.apk`

## Termux phone-only build
Termux-এ JDK 17, Gradle 8.13, Android command-line SDK, platform 35, build-tools এবং প্রয়োজনীয় storage/RAM থাকতে হবে। SDK setup ফোনভেদে আলাদা হতে পারে। SDK path `local.properties`-এ বসানোর পর:

```bash
gradle wrapper --gradle-version 8.13
./gradlew assembleDebug
```

## Phase 1-এর সীমা
- SMS, calls, YouTube search, app launching, always-on wake word, background microphone service এবং AI APK Builder এখনো যোগ করা হয়নি।
- Voice chat চালাতে app খুলে CONNECT ও START VOICE চাপতে হবে।
- Android 12+/14+ background microphone ও foreground service সীমাবদ্ধতার কারণে always-on background listening এই phase-এ নেই।
- Gemini model availability/voice/API schema পরিবর্তিত হলে client update লাগতে পারে।

## প্রধান ফাইল
- `ai/GeminiLiveClient.kt` — WebSocket protocol
- `voice/AudioEngine.kt` — microphone এবং playback
- `ui/JessicaViewModel.kt` — state ও orchestration
- `ui/OrbView.kt` — animated orb
- `MainActivity.kt` — app UI
