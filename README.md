# apps — Android builds

Two signed Android apps, published as static downloads.

* **منبه** (`com.kreim.monbeh`) — alarm clock, `monbeh.apk`, versionCode 1, versionName 1.0
* **العوامة في الشارع** (`com.kreim.floatgame`) — offline WebView wrapper for the HTML5 game,
  `floatgame.apk`, versionCode 3, versionName 1.1, 86 bundled assets

Both are `minSdk 26` (Android 8.0) / `targetSdk 34`, signed with the owner's private keys.
No keystore, password or signing configuration is in this repository. `build.sh` inside each
source zip reads the keystore from `$KEYSTORE` and its password from `$KS_PASS_FILE`.

Source zips hold the build source only; the game's 86 web assets are not included (they are
the published site at https://kreim2027-cloud.github.io/float-game-godot/).
