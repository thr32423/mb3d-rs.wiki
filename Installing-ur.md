# انسٹال کرنا

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · [[العربية|Installing-ar]] · **اردو** · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

mb3d-rs کو کسی انسٹالیشن کی ضرورت نہیں: اپنے سسٹم کا آرکائیو
[تازہ ترین ریلیز](https://github.com/thr32423/mb3d-rs/releases/latest) سے ڈاؤن لوڈ کریں، اسے کھولیں اور **Mandelbulb3D** شروع کریں۔
فولڈر کی ترتیب Mandelbulb3D کی انسٹالیشن جیسی ہے، MB3D کے فارمولوں، نقشوں
اور 80 مثالی پیرامیٹر فائلوں کے ساتھ۔

## Windows

1. `mb3d-rs-windows-x64.zip` ڈاؤن لوڈ کریں اور اسے کھولیں (دائیں کلک ▸ *Extract all*)۔
2. کھلے ہوئے فولڈر میں `Mandelbulb3D.exe` شروع کریں۔
3. اگر Windows *Windows protected your PC* دکھائے تو *More info* ▸ *Run anyway* پر کلک کریں۔
   پروگرام کسی ادائیگی والے سرٹیفکیٹ سے دستخط شدہ نہیں؛ README میں
   [کیا اسے چلانا محفوظ ہے؟](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ur.md#is-it-safe-to-run-check-it-yourself) دیکھیں۔

اپ ڈیٹ کے لیے نیا ورژن پرانے فولڈر کے اوپر کھولیں: اس فولڈر میں آپ کی
ترتیبات اور تاریخچہ برقرار رہتے ہیں (نیچے *آپ کی فائلیں کہاں ہیں* دیکھیں)۔

## macOS

1. `mb3d-rs-macos-arm64.tar.gz` (Apple silicon، M1 اور بعد کے) یا
   `mb3d-rs-macos-x64.tar.gz` (Intel) ڈاؤن لوڈ کریں اور اسے کھولیں۔
2. macOS ڈاؤن لوڈ کیے گئے غیر دستخط شدہ پروگراموں کو روکتا ہے۔ کھلے ہوئے فولڈر میں
   Terminal میں ایک بار چلائیں: `xattr -dr com.apple.quarantine .`
3. **Mandelbulb3D** شروع کریں۔

## Linux

تین طریقے، ایک چن لیں:

- **ڈاؤن لوڈ اسکرپٹ** (بعد میں اپ ڈیٹ بھی کرتا ہے): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  پروگرام کو `~/mb3d-rs` میں رکھتا ہے، Mandelbulb3D کو ایپلیکیشن مینیو میں اور
  `Mandelbulb3D` اور `mb3d` کمانڈز شامل کرتا ہے۔ اپ ڈیٹ کے لیے اسے دوبارہ چلائیں؛
  `sh ~/mb3d-rs/download.sh --uninstall` مینیو اندراج اور کمانڈز ہٹا دیتا ہے۔
- **ایک پیکیج:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian، Ubuntu، Mint) یا
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora، RHEL، Rocky؛ openSUSE: `sudo zypper install`)۔
- **آرکائیو:** `mb3d-rs-linux-x64.tar.gz` کھولیں اور `./Mandelbulb3D` شروع کریں۔

Linux پروگرام تقریباً 2018 کے بعد کی ڈسٹری بیوشنز پر چلتے ہیں (Ubuntu 18.04،
Debian 10، RHEL 8 اور نئی)۔

## آپ کی فائلیں کہاں ہیں

**ڈاؤن لوڈ کیے گئے آرکائیوز اور ڈاؤن لوڈ اسکرپٹ** سب کچھ پروگرام کے فولڈر میں
رکھتے ہیں، جیسے Mandelbulb3D کرتا ہے: `Mandelbulb3D.ini`، پری سیٹس،
`History`، `BigRenders`، `Meshes` اور `ShaderCache`۔

**انسٹال شدہ پیکیجز** (`.deb`، `.rpm`، ایسا فولڈر جس میں آپ لکھ نہیں سکتے)
اس کے بجائے آپ کے صارف فولڈرز استعمال کرتے ہیں:

| کیا | Linux | Windows |
|---|---|---|
| ترتیبات اور پری سیٹس | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| تاریخچہ، بڑے رینڈرز، میشز | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| شیڈر کیش، نامکمل رینڈرز | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**آپ کے اپنے یا نئے فارمولے، نقشے اور تھیمز** `~/.local/share/mb3d-rs` (Windows
پر `%APPDATA%\mb3d-rs`) میں `M3Formulas`، `M3Maps` اور `Themes` میں جاتے ہیں،
آپ نے جس طریقے سے بھی انسٹال کیا ہو۔ یہ ساتھ آنے والوں کے علاوہ استعمال ہوتے ہیں
اور اسی نام کی ساتھ آنے والی فائل کی جگہ لے لیتے ہیں۔

اگلا: [شروعات](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md)۔
