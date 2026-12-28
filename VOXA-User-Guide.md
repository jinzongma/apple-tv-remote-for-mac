# VOXA Installation & User Guide

**English** · [简体中文](./VOXA-User-Guide.zh-CN.md)

VOXA turns an Apple TV Siri Remote into a remote input device for your Mac, with button mapping, touch controls, Shortcuts integration, and configurable scenes. Since 2.3.0 it also works with the Xiaomi Bluetooth Remote 2 Pro and the Sogou E1.

Voice Pro (paid) lets you use the remote's microphone directly as a microphone input on your Mac. It works with the Siri Remote, the Xiaomi Bluetooth Remote 2 Pro and the Sogou E1.

## System Requirements

- Apple Silicon Mac (M1, M2, M3, M4, or newer)
- macOS 13 Ventura or later
- A remote connected to the Mac over Bluetooth: Apple TV Siri Remote, Xiaomi Bluetooth Remote 2 Pro, or Sogou E1

> The current installer is arm64-only. It supports Apple Silicon Macs and does not support Intel Macs.

## Installation

1. Download `VOXA-2.3.0-Build110.dmg` from [Releases](https://github.com/jinzongma/apple-tv-remote-for-mac/releases/latest).
2. Double-click the DMG to open it.
3. Drag `Voxa.app` into the Applications folder shown on the right.
4. Open Applications in Finder and double-click `Voxa.app`.

## First Use

1. Open VOXA.
2. Grant Accessibility and Input Monitoring permissions when prompted. After changing permissions, quit VOXA completely and reopen it.
3. In macOS System Settings → Bluetooth, confirm that your remote is connected.
4. If you are not using a Siri Remote, pick your remote under Device Settings → Remote → Model (see the next section).
5. Open Mapping in VOXA, select a remote button, and configure its action.
6. To use different mappings by app, click Add Scene on the Scenes page, choose an app, and turn its switch on.

## Choosing Your Remote

Pick Siri Remote, Xiaomi Bluetooth Remote 2 Pro or Sogou E1 under Model at the top of Device Settings → Remote, or at the top of the Mapping page.

- VOXA only takes over the remote you picked.
- Each remote keeps its own buttons, scenes and volume button settings, so switching loses nothing.
- All three remotes can be held to talk (Voice Pro); the sound goes into "Voxa Microphone". For the Xiaomi remote and the E1, finish voice setup on the Voice Pro page first.
- The touch surface and the outer-ring gestures are Siri Remote only.

### Xiaomi Bluetooth Remote 2 Pro

1. Pair and connect the remote in macOS System Settings → Bluetooth.
2. In VOXA, choose Xiaomi Bluetooth Remote 2 Pro under Device Settings → Remote → Model.

While VOXA is running it takes over the remote's buttons; quit VOXA or switch to another remote and it acts as a plain keyboard again. Hold the Voice Button while you talk. If "Still sending… keep holding" appears at the top of the screen after you finish, keep holding until it changes to "You can let go now"; letting go earlier cuts off the end of the sentence.

### Sogou E1

The E1 has to be in external mode. VOXA uses the E1's left button (标记键, mark), right button (录音键, record) and the two volume buttons on its left side; the middle button stays with the E1's own interface.

The E1 screens in VOXA are in Chinese for now, so the labels below are given in Chinese with a translation. In the Model picker the E1 appears as 搜狗 E1.

1. Choose 搜狗 E1 under Device Settings → Remote → Model, then click 加入 E1… (Add E1…).
2. Step 1, Bluetooth: click Open Bluetooth Settings, find "E1 触控板" (E1 Trackpad) and click Connect. Check that the 6-digit number on the E1 screen matches, click Pair on the Mac, then press the right button on the E1 to accept.
3. Step 2, Wi-Fi: the E1 sends its sound to the Mac over Wi-Fi, so join the E1 to the same network as the Mac (the E1 supports WPA2 Personal and open networks only). You can skip this and do it later with 设置 E1 的 Wi-Fi… (E1 Wi-Fi Settings…) in the Remote card.
4. Step 3: check that Bluetooth, sound and Wi-Fi are all fine, then click 完成 (Done).

Record button: press once to turn the microphone on (VOXA also presses your dictation shortcut once) and talk without holding; press again to turn it off. You can also hold to talk and let go to stop.

**Screen shortcuts**: the E1 screen has a left and a right page with 6 tiles each. In external mode, swipe in from the left or right edge of the E1 screen to open them, then tap a tile to run it. To set them up, choose 搜狗 E1 on the Mapping page and click a tile under 屏幕捷径 (Screen Shortcuts) below the remote. A tile can open an app, send a keyboard shortcut, run a shortcut (Voice Pro), type some text and press Return, click the mouse, lock the screen or turn the display off. Its name (up to 4 characters) shows on the E1; leave it empty and VOXA picks one.

**Volume buttons**: set the E1's two volume buttons on the Mapping page like any other button. Out of the box they change the Mac's system volume.

## Updating an Older Version

1. Quit VOXA if it is running.
2. Open the new DMG.
3. Drag the new `Voxa.app` into Applications and choose Replace.
4. Reopen VOXA. Existing button mappings and settings are normally preserved.
5. If you have set up voice, VOXA shows "Voice service needs an update". Click Update and enter your Mac password once; voice pauses for a few seconds while it updates.

## Ask an AI Assistant

Not sure how to set something up (for example, using Doubao or Typeless dictation with the Siri button)? An AI assistant can walk you through it:

1. In VOXA, open Device Settings and click Copy Guide in Ask an AI Assistant at the top, or copy all of [VOXA-AI-Guide.md](./VOXA-AI-Guide.md).
2. Paste it into ChatGPT, Claude, Doubao or another assistant, then ask your question, such as "I use Typeless; how should I set up the Siri button?"

It can also write a scene preset file for you; import it in VOXA under Scenes → Add Scene → Import Preset.

## Troubleshooting

### Button Mappings Do Not Respond

Check that Accessibility and Input Monitoring permissions are enabled, then quit VOXA completely and reopen it. Avoid keeping multiple copies of the same VOXA version. With a Xiaomi remote or an E1, check that the right remote is picked under Device Settings → Remote → Model.

### Siri Remote Is Not Found

In macOS System Settings → Bluetooth, confirm that the remote is paired and shown as connected, then return to VOXA and reconnect.

### No Sound from the E1

- Make sure the E1 is in external mode and connected to Wi-Fi.
- Allow VOXA in System Settings → Privacy & Security → Local Network.
- If your router has AP isolation (client isolation) turned on, the E1 and the Mac cannot reach each other; turn it off.

### "Voice service needs an update" After Updating

Click Update and enter your Mac password once. If you clicked Later, open the Voice Pro page and click Fix to finish the update (Device Settings also shows a reminder at the top).

### Moving to a new Mac (Voice Pro)

1. On the new Mac, sign in with the same Apple ID and turn on iCloud Keychain in System Settings.
2. Install VOXA on the new Mac, open Voice Pro, and click “Activate on This Mac”.
3. Click “Move to This Mac”. Voice turns off on the old Mac. Up to 2 moves per 30 days.

No iCloud Keychain? Email us and we'll move it for you.

## Version Information

- Current version: **VOXA 2.3.0 (Build 110)**
- Installer: Developer ID signed and notarized by Apple
- SHA-256: `b3b15b50115599025a8755b3167e6a8ca123566ce56d64a4a4735f6e6ecb472a`

## Contact

For questions or feedback, choose Send Feedback… from the VOXA menu bar icon, or email [huabeijinzongma@icloud.com](mailto:huabeijinzongma@icloud.com).
