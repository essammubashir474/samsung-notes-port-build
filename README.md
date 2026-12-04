# Samsung Notes for non-Samsung phones (Android 17)

Samsung Notes 4.4.49.69 for phones that are not made by Samsung, **with Samsung account sign-in and Samsung Cloud sync**. Your existing notes download, and notes you make on the phone upload, like on a Galaxy phone. No root, no Samsung Account app, no other Samsung apps needed.

**Port by Essam.** Built from Samsung's own APK; Samsung's name, icon and features are unchanged.

Tested on a non-Samsung phone with Android 17.

## Download

Get `SamsungNotes-4.4.49.69-port-v6.apk` from the [latest release](../../releases/latest).

## Install

1. If another Samsung Notes is installed (another mod, or Samsung's own), uninstall it first. Notes stored only in it are deleted; notes already synced to Samsung Cloud come back after you sign in.
2. Download the APK on your phone and open it. Allow your browser or file manager to install apps if Android asks.
3. Open Samsung Notes and tap **Sign in**. Sign in on Samsung's page with your email and password, plus 2-step verification if you use it.
4. Open Settings > Sync with Samsung account and switch it on. Your notes download.

Updates from this repo install over the app and keep your notes and sign-in.

## What works (tested on a non-Samsung phone)

- Opening the app, creating and editing notes, handwriting
- Samsung account sign-in
- Downloading existing notes from Samsung Cloud
- Uploading notes made on the phone
- Automatic sync, and the Sync now button

## How sign-in works

Samsung Notes has its own sign-in screen for phones without Samsung's Account app: Samsung's real page at `account.samsung.com`, shown inside Notes. Samsung's build left it unfinished: the page signed you in, but Notes threw the result away. This port finishes it. Your password goes straight to Samsung.

The Samsung Account app is not used, because it only serves apps signed by Samsung.

**"Sign in with Google" does not work** on that page: Google blocks its sign-in inside apps. Use your Samsung account email and password.

## Privacy

- No permissions added.
- The port contacts only Samsung's servers, the same ones Samsung Notes uses. Its one addition is renewing your sign-in at Samsung's token server.
- Your sign-in is stored encrypted, with a key kept in your phone's Android Keystore, and is never written to logs.
- Samsung Cloud registers each phone under an ID. Samsung's build uses your IMEI for it, which other apps can't read. This port gives Samsung Cloud an app-specific Android ID instead, which Samsung's code hashes before sending. The IMEI is never read.
- Samsung's own analytics and crash reports are left as they are in Samsung's app.

## Known limitations

- Galaxy AI, S Pen-only features, cover screen and Knox features are not available, as on any non-Samsung phone.
- Shared notebooks and co-editing need Samsung services that non-Samsung phones don't have, and probably don't work.
- Not yet tested: renewal of the sign-in after it expires (about a day after signing in; if Samsung refuses it, Notes asks you to sign in again and nothing is lost), signing out, voice recordings, PDF and Office export, note locking with a Samsung account.
- Tested on one phone so far. Other non-Samsung phones with Android 10 or newer and a 64-bit ARM processor should work the same way; reports from other phones are welcome in Issues.

## Support

If this port is useful to you, you can support the work on [Ko-fi](https://ko-fi.com/essam474) or [Liberapay](https://liberapay.com/essam474).

## Disclaimer

Not affiliated with Samsung. Samsung Notes and the Samsung name belong to Samsung Electronics. This is an unofficial port for people who want to use their Samsung Notes on another phone.
