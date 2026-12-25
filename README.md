# AAPSClient for iPhone, unsigned build

This repository holds only a build recipe. It takes AAPSClient from a release of
[nightscout/AndroidAPS](https://github.com/nightscout/AndroidAPS), changes nothing in it,
and builds an unsigned `.ipa` file. The AAPS developers did not make this recipe and do not support it.

- Run it: **Actions → AAPSClient unsigned build → Run workflow**. The default release is 4.0.1.
- The file is in the finished run, under **Artifacts**.
- Sign it with your own Apple ID before you install it. iOS 17 or later is needed.
