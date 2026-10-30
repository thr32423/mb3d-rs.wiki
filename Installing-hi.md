# इंस्टॉल करना

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · [[اردو|Installing-ur]] · **हिन्दी** · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs को किसी इंस्टॉलेशन की ज़रूरत नहीं: अपने सिस्टम का आर्काइव
[नवीनतम रिलीज़](https://github.com/thr32423/mb3d-rs/releases/latest) से डाउनलोड करें, उसे अनपैक करें और **Mandelbulb3D** शुरू करें।
फ़ोल्डर की बनावट Mandelbulb3D इंस्टॉलेशन जैसी है, MB3D के
फ़ॉर्मूलों, मैप और 80 उदाहरण पैरामीटर फ़ाइलों के साथ।

## Windows

1. `mb3d-rs-windows-x64.zip` डाउनलोड करें और उसे अनपैक करें (राइट क्लिक ▸ *Extract all*)।
2. अनपैक किए गए फ़ोल्डर में `Mandelbulb3D.exe` शुरू करें।
3. अगर Windows *Windows protected your PC* दिखाए, तो *More info* ▸ *Run anyway* पर क्लिक करें।
   प्रोग्राम किसी सशुल्क प्रमाणपत्र से हस्ताक्षरित नहीं है; README में
   [क्या इसे चलाना सुरक्षित है?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.hi.md#is-it-safe-to-run-check-it-yourself) देखें।

अपडेट करने के लिए, नया संस्करण पुराने फ़ोल्डर के ऊपर अनपैक करें: उस फ़ोल्डर में आपकी सेटिंग और
इतिहास बने रहते हैं (नीचे *आपकी फ़ाइलें कहाँ हैं* देखें)।

## macOS

1. `mb3d-rs-macos-arm64.tar.gz` (Apple silicon, M1 और बाद के) या
   `mb3d-rs-macos-x64.tar.gz` (Intel) डाउनलोड करें और उसे अनपैक करें।
2. macOS बिना हस्ताक्षर वाले डाउनलोड किए गए प्रोग्रामों को रोकता है। अनपैक किए गए फ़ोल्डर में, Terminal में
   एक बार चलाएँ: `xattr -dr com.apple.quarantine .`
3. **Mandelbulb3D** शुरू करें।

## Linux

तीन तरीक़े, कोई एक चुनें:

- **डाउनलोड स्क्रिप्ट** (बाद में अपडेट भी करती है): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  प्रोग्राम को `~/mb3d-rs` में रखती है, Mandelbulb3D को एप्लिकेशन मेनू में जोड़ती है और
  `Mandelbulb3D` और `mb3d` कमांड बनाती है। अपडेट करने के लिए इसे फिर से चलाएँ;
  `sh ~/mb3d-rs/download.sh --uninstall` मेनू प्रविष्टि और कमांड हटा देता है।
- **एक पैकेज:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian, Ubuntu, Mint) या
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora, RHEL, Rocky; openSUSE: `sudo zypper install`)।
- **आर्काइव:** `mb3d-rs-linux-x64.tar.gz` अनपैक करें और `./Mandelbulb3D` शुरू करें।

Linux प्रोग्राम लगभग 2018 और उसके बाद के डिस्ट्रीब्यूशन पर चलते हैं (Ubuntu 18.04,
Debian 10, RHEL 8 और नए)।

## आपकी फ़ाइलें कहाँ हैं

**डाउनलोड किए गए आर्काइव और डाउनलोड स्क्रिप्ट** सब कुछ
प्रोग्राम के फ़ोल्डर में रखते हैं, जैसे Mandelbulb3D करता है: `Mandelbulb3D.ini`, प्रीसेट,
`History`, `BigRenders`, `Meshes` और `ShaderCache`।

**इंस्टॉल किए गए पैकेज** (`.deb`, `.rpm`, ऐसा फ़ोल्डर जिसमें आप लिख नहीं सकते) इसके बजाय
आपके उपयोगकर्ता फ़ोल्डरों का उपयोग करते हैं:

| क्या | Linux | Windows |
|---|---|---|
| सेटिंग और प्रीसेट | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| इतिहास, बड़े रेंडर, मेश | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| शेडर कैश, अधूरे रेंडर | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**आपके अपने या नए फ़ॉर्मूले, मैप और थीम** `~/.local/share/mb3d-rs` (Windows पर
`%APPDATA%\mb3d-rs`) में `M3Formulas`,
`M3Maps` और `Themes` में जाते हैं, आपने चाहे जिस तरह इंस्टॉल किया हो। ये साथ आने वालों के
अतिरिक्त इस्तेमाल होते हैं और उसी नाम की साथ आई फ़ाइल की जगह लेते हैं।

आगे: [शुरुआत करें](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md)।
