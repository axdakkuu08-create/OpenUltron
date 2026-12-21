# Open Ultron for Android

The Ultron HUD on your phone. It runs in two modes and switches by itself:

- **Linked to your PC**: when the PC answers over Tailscale, the phone uses the PC's
  brain and tools, its Ultron voice, and the same chat history as the PC.
- **Standalone**: away from the PC, the phone answers with free cloud keys (copied from
  your PC when you link, or added on the phone) or with Google's Gemma running on the
  phone itself, and speaks with Android's voice. If one fails, the next one answers. Chats
  are kept on the phone and added to the PC's history the next time it links.

Tested on an Android 14 emulator so far, not yet on a real phone. There is no APK to
download yet: see Build.

## Set up without a PC

The first start asks how Ultron should think (later: Settings > **Set up Ultron's brain**):

- **AI key**: the app opens OpenRouter, NVIDIA or Google (free), or Claude or OpenAI (paid);
  you create a key, copy it, and tap **Paste my key**. It is tried before it is saved. With more than one key, Ultron
  switches when one is busy. Google's is the most reliable for photos; on its free plan,
  Google may use what you send to improve its products. A paid AI is never used until you
  switch it on and accept the cost warning.
- **On this phone**: downloads Gemma 4 E2B once (2.5 GB, on Wi-Fi). Private, works offline,
  sees pictures. Best on phones with 6 GB of memory or more.

OmniRoute runs on a PC: link the phone to use it.

## Link your PC (once)

1. Install [Tailscale](https://tailscale.com/download) on the PC and the phone, and sign
   in to the same account on both.
2. On the PC, in a terminal: `tailscale serve --bg 8001` (8001 is Ultron's API port;
   use yours). Only devices on your tailnet can reach it.
3. In the Ultron HUD on the PC: Settings > Phone > **Pair my phone**. It shows a QR code.
4. On the phone, open Ultron: Settings > **Scan the QR code**, and say yes to linking.
   (Or type in the PC address and pairing key shown under the code.)

Tap the core to talk. **Unpair all phones** on the PC locks every phone out at once.

## Security

- The PC answers from off the machine only with the pairing key, on every route.
- Pairing and unpairing work only on the PC itself, never from the phone.
- Linking copies only free-provider AI keys (NVIDIA, OpenRouter and Google). Paid
  Claude/OpenAI keys and custom-provider keys stay on the PC and are never transferred
  automatically. Add a key separately on the phone if you choose to use that provider.
  Mail, Telegram and calendar secrets are never sent.
- Unpairing stops the phone reaching the PC, but keys already copied stay on it: tap
  **Forget this PC and its AI keys** there, or make new keys if the phone is lost.
- Keys stay on the phone, out of Android backups, and go only to their own AI service.
- The app has no remote-control server of its own and cannot act on the phone.

## Build

Needs JDK 17, the Android SDK platform 37 preview (the Gradle project currently sets
compileSdk/targetSdk to 37), NDK 27.2.12479018, and Rust's aarch64 Android target.
Debug builds remain debuggable for testing but do not permit cleartext HTTP.

```
cd frontend && npm run build:tauri
cd ../android && ../frontend/node_modules/.bin/tauri android build --apk --debug --target aarch64
```

The APK lands in `src-tauri/gen/android/app/build/outputs/apk/`. Treat debug APKs
as test artifacts only; do not enter real provider keys until encrypted Android Keystore
storage and remaining plugin/network hardening are complete.
