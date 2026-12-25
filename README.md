# Carbon Audio

**Pure Lossless. Zero Bloat. Hardware-Aware Android Audio Player (~390 KB).**

Built independently by **Bhuvan** (16), Carbon Audio is a lightweight native Android music player focused on local lossless playback, honest **Signal Path** reporting, and chasing the hardest route in mobile audio: **Direct PCM straight through a built-in 3.5 mm headphone jack** (plus USB DAC exclusive support).

---

## Download
Grab the latest signed APK from the **[Releases](https://github.com/podavulabhuvaneswar0707-creator/Carbon-Music/releases)** page.

*(Note: Source code is private. Only the compiled APK is distributed via Releases.)*

---

## Compatibility & Android Mixer Bypass
- **Works across most Android phones (Android 7.0+ / API 24+)** with automatic, device-aware output selection.
- **Built-in 3.5 mm Jack (Direct PCM):** Probes low-level direct PCM paths (`AUDIO_OUTPUT_FLAG_DIRECT` on supported Android 10 devices) and AAudio Exclusive / Direct AudioTrack candidates where the OEM firmware exposes them.
- **USB DAC Exclusive:** Supports external USB DACs and dongles with dedicated USB host streaming (and Android 14+ bit-perfect mixer attributes where supported by the phone and DAC).
- **The Mixer Reality Statement:**
  > *If an app cannot bypass Android's AudioFlinger mixer on your device, no unrooted app can—because routing, direct-output profiles, and HAL mixer behavior are enforced by the Android OS and vendor firmware, not by a UI badge.*
- **Fallback Protection:** On devices that restrict direct output (such as budget tablets or locked OEM HALs), Carbon fails closed and reports the real active path (`OpenSL ES` or shared Android mixer) instead of faking a "Hi-Res" or "Bit-Perfect" badge.

---

## Key Features
- **Ultra-Lightweight:** Under **400 KB**—no ads, no bloat, no heavy frameworks.
- **Native C++ FLAC Decoding:** Powered by `dr_flac` with built-in **FLAC MD5 checksum verification** to confirm exact sample decoding.
- **Wide Format Support:** Plays local **FLAC**, **WAV**, **ALAC**, **MP3**, **AAC**, **M4A**, **OGG/OGA**, and **Opus** files (subject to device codec support).
- **Signal Path Transparency:** Tap the status line while playing to inspect the exact backend opened, sample rate, bit depth, and whether the Android mixer was bypassed.
- **Core Essentials:** Gapless-friendly local library, queue reordering, sleep timer, and built-in equaliser (automatically disabled in Bit-Perfect mode).

---

## Permissions Summary
- **Storage / Read Media Audio:** Read your local music files.
- **Foreground Service & Wake Lock:** Keep playback running cleanly with the screen off.
- **Notifications:** Playback controls.
- **Modify Audio Settings:** Output control and equaliser.
- **Record Audio (optional, Android 9+ USB mode only):** Required by Android to open USB-C DACs/headsets that expose a mic interface. Zero audio is recorded.
- **Internet:** Used solely for lightweight background version/status checks so playback remains offline-friendly.

