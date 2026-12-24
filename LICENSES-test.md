# Third-party code in the Wi-Fi test page

| Name | Version | Licence | Used for | Fetched from (23 Dec 2026) | SHA-256 |
|---|---|---|---|---|---|
| qrcode-generator, (c) 2009 Kazuhiko Arase | 2.0.4 (tag js2.0.4) | MIT | making codes | https://raw.githubusercontent.com/kazuhikoarase/qrcode-generator/js2.0.4/js/dist/qrcode.js | 79ec86f82856005b1c887905cfccfcfbec3821ca61c7fd5a952faa5f778f791c |
| jsQR (GitHub: cozmo) | 1.4.0 (commit 8e6a036beafa7053dd44b1b76ac578d22b1b3311) | Apache-2.0 | reading codes | https://raw.githubusercontent.com/cozmo/jsQR/master/dist/jsQR.js | 3325b0888fa4745c4e6940897d8c4f426fbaae76901fcbfe1871a04e90a51655 |

Both files are unmodified in `vendor/`, with their full licence texts beside them and inside `index.html`.

Read for the method only, no code copied:
- magarcia/qwbp (code MIT, specification CC BY 4.0), https://github.com/magarcia/qwbp : send only the parts of the offer that change.
- ttomohisa/htmlapps-one-second-montage, docs/WEBRTC_QR_PAIRING.md, https://github.com/ttomohisa/htmlapps-one-second-montage : wait for the full address list; allow for slow hand-over.

Page code and Rexie's drawing are original.
