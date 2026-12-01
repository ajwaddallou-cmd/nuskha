# Nuskha

Offline-first German dictation keyboard for Android. Type, dictate and clean up text in any app without your words leaving the phone.

## Features

- Custom input method (IME) with text insertion, delete, shift and number keys
- On-device speech recognition via Android's SpeechRecognizer — it refuses cloud fallback
- Local dictionary, text snippets, rule-based text cleanup, text actions and bounded history
- Optional AI cleanup through a self-hosted Cloudflare Worker: strictly opt-in, per-device pairing code, device key generated on-device and stored wrapped in Android Keystore, atomic single-use pairing (Durable Object), soft per-day rate limit
- Standalone setup/settings app
- No Gradle build: a single `build.sh` compiles, packages and signs the APK directly with the Android SDK

## Privacy

Offline by default. `RECORD_AUDIO` is used for dictation only; `INTERNET` is used only for the opt-in cleanup service. No analytics, no ads, no third-party SDKs. No secrets in this repo: device keys are generated per device at pairing time. The security model for the opt-in server cleanup is documented in `docs/server-cleanup-concept.md`.

## Status

Preview. Emulator CI covers build, install and launch. Not yet verified on a real device (IME lifecycle, microphone results, Keystore behavior); SpeechRecognizer availability varies by device. No signed production release yet, not on Google Play.

## Build

Requires the Android SDK (platform `android-35`, build-tools `35.0.0`), a JDK and Python 3:

```bash
./build.sh
```

Output: `build/Nuskha-preview.apk` (debug-signed). The CI workflow `.github/workflows/android-test.yml` runs the same build plus an emulator smoke test.

## Roadmap

- Real-device verification of the keyboard, dictation and Keystore flows
- AI style switching and tool actions
- In-app design switcher
- Signed production release and privacy review for public distribution

## License

Apache-2.0, see [LICENSE](LICENSE).
