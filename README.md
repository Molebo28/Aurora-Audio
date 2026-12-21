# Aurora Audio

Aurora is a music and media player for Android and desktop. On your phone, it gives you a place for your music library, favourite radio stations, and the sound settings you use most. On a computer, it plays local music and video. Switch to Living Room when you want to browse movies and shows from the couch.

The Android app can also act as a remote for Living Room after you pair it with Aurora Desktop. In Living Room, you can change the volume from the playback bar and turn navigation sounds or background motion on or off in Settings.

## Downloads

Open **Releases** on GitHub and choose the build for your platform.

| Platform | Version | Download |
| --- | --- | --- |
| Android | 2.12.4 | Signed APK for direct installation |
| Windows x64 | 0.30.1 | Unsigned preview installer, tested on Windows 10 22H2 |
| Linux x64 | 0.30.1 | Terminal installer, tested on Ubuntu 24.04 |
| macOS | Pending | The installer is still in preparation |

On Windows, open the setup executable and review the installation agreement. On Linux, run the setup from a terminal in your download folder.

```bash
bash AuroraDesktop-0.30.1-linux-x64-setup.run
```

## What's public and what's private

**Public downloads.** This repository is for Aurora builds, release notes, and documentation. The Windows and Linux installers include the preview agreement, terms, and privacy notice.

**Private development.** Aurora's own Android, desktop, and backend source code is maintained in a separate development workspace. Signing keys, service credentials, and unreleased assets stay private.

**Open-source software.** Aurora uses libraries from projects including FFmpeg, Qt, and AndroidX Media3. Each component keeps its own license. The desktop builds include third-party notices and license texts. [FFmpeg licensing](https://ffmpeg.org/legal.html) · [Qt licensing](https://doc.qt.io/qt-6/licensing.html) · [AndroidX Media3 license](https://github.com/androidx/media/blob/release/LICENSE)

The Android 2.12.4 APK should be offered alongside its matching codec source archive, `Aurora-2.12.1-codec-source.zip`. The archive includes the codec source and instructions for rebuilding or replacing the libraries.

## Feedback

If you run into a problem, include your Aurora version, your device or operating system, and what you were doing when it happened. Leave out personal file paths, passwords, and pairing codes from any screenshots or logs you share.
