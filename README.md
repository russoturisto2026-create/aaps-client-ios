# AAPSClient for iPhone, unsigned build

This repository holds a build recipe and one patch. It takes AAPSClient from a release of
[nightscout/AndroidAPS](https://github.com/nightscout/AndroidAPS), adds the patch,
and builds an unsigned `.ipa` file. The AAPS developers did not make this recipe and do not support it.

- Run it: **Actions → AAPSClient unsigned build → Run workflow**. The default release is 4.0.1.
- The file is in the finished run, under **Artifacts**.
- Sign it with your own Apple ID before you install it. iOS 17 or later is needed.

## What the patch changes

`patches/keep-running-in-background.patch` keeps the app running in the background, so glucose
arrives while the app is not on the screen. iOS stops an app in the background unless it plays audio,
so the app plays silence there.

- It uses more battery.
- It stops when you swipe the app away. A phone call can stop it too.
- When the app has stopped, iOS shows a notification about it after 4 to 5 minutes. It needs the
  notification permission, and it makes no sound on a muted phone.
- Do not rely on it as your only alarm.
