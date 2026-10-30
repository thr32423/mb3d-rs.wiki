# التثبيت

<!-- languages:start -->
[[English|Installing]] · [[Deutsch|Installing-de]] · [[Español|Installing-es]] · [[Français|Installing-fr]] · [[Bahasa Indonesia|Installing-id]] · [[Italiano|Installing-it]] · [[Nederlands|Installing-nl]] · [[Polski|Installing-pl]] · [[Português|Installing-pt]] · [[Kaszëbsczi|Installing-csb]] · **العربية** · [[اردو|Installing-ur]] · [[हिन्दी|Installing-hi]] · [[日本語|Installing-ja]] · [[한국어|Installing-ko]] · [[简体中文|Installing-zh-CN]] · [[繁體中文|Installing-zh-TW]]
<!-- languages:end -->

لا يحتاج mb3d-rs إلى تثبيت: نزّل الأرشيف الخاص بنظامك من
[أحدث إصدار](https://github.com/thr32423/mb3d-rs/releases/latest)، وفكّ ضغطه وشغّل **Mandelbulb3D**.
والمجلد مرتّب كتثبيت Mandelbulb3D، مع صيغ MB3D
وخرائطه و80 ملف معاملات نموذجيًا.

## Windows

1. نزّل `mb3d-rs-windows-x64.zip` وفكّ ضغطه (نقرة يمنى ▸ *Extract all*).
2. شغّل `Mandelbulb3D.exe` في المجلد المفكوك.
3. إن أظهر Windows رسالة *Windows protected your PC*، فانقر *More info* ▸ *Run anyway*.
   فالبرنامج غير موقَّع بشهادة مدفوعة؛ انظر
   [هل تشغيله آمن؟](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ar.md#is-it-safe-to-run-check-it-yourself) في README.

للتحديث، فكّ ضغط الإصدار الجديد فوق المجلد القديم: تبقى إعداداتك
وسجلّك في ذلك المجلد (انظر *أين توجد ملفاتك* أدناه).

## macOS

1. نزّل `mb3d-rs-macos-arm64.tar.gz` (معالجات Apple silicon، M1 وما بعده) أو
   `mb3d-rs-macos-x64.tar.gz` (Intel) وفكّ ضغطه.
2. يحظر macOS البرامج المنزَّلة غير الموقَّعة. في المجلد المفكوك، شغّل مرة واحدة
   في Terminal: `xattr -dr com.apple.quarantine .`
3. شغّل **Mandelbulb3D**.

## Linux

ثلاث طرق، اختر إحداها:

- **سكربت التنزيل** (ويحدّث لاحقًا أيضًا): `curl -fsSL https://raw.githubusercontent.com/thr32423/mb3d-rs/master/download.sh | sh`
  يضع البرنامج في `~/mb3d-rs`، ويضيف Mandelbulb3D إلى قائمة التطبيقات
  والأمرين `Mandelbulb3D` و`mb3d`. شغّله مرة أخرى للتحديث؛
  و`sh ~/mb3d-rs/download.sh --uninstall` يزيل مدخل القائمة والأمرين.
- **حزمة:** `sudo apt install ./mb3d-rs-linux-x64.deb` (Debian وUbuntu وMint) أو
  `sudo dnf install ./mb3d-rs-linux-x64.rpm` (Fedora وRHEL وRocky؛ وعلى openSUSE: `sudo zypper install`).
- **الأرشيف:** فكّ ضغط `mb3d-rs-linux-x64.tar.gz` وشغّل `./Mandelbulb3D`.

تعمل برامج Linux على التوزيعات من نحو عام 2018 فصاعدًا (Ubuntu 18.04،
وDebian 10، وRHEL 8 وما بعدها).

## أين توجد ملفاتك

**الأرشيفات المنزَّلة وسكربت التنزيل** تُبقي كل شيء في
مجلد البرنامج، كما يفعل Mandelbulb3D: `Mandelbulb3D.ini`، والإعدادات الجاهزة،
و`History` و`BigRenders` و`Meshes` و`ShaderCache`.

**الحزم المثبَّتة** (`.deb` و`.rpm`، أو مجلد لا تستطيع الكتابة فيه) تستخدم
مجلدات المستخدم بدلًا من ذلك:

| ماذا | Linux | Windows |
|---|---|---|
| الإعدادات والإعدادات الجاهزة | `~/.config/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| السجل، والتصييرات الكبيرة، والشبكات | `~/.local/share/mb3d-rs` | `%APPDATA%\mb3d-rs` |
| ذاكرة المظلّلات المؤقتة، والتصييرات غير المكتملة | `~/.cache/mb3d-rs` | `%LOCALAPPDATA%\mb3d-rs` |

**صيغك وخرائطك وسماتك الخاصة أو الأحدث** توضع في `M3Formulas`
و`M3Maps` و`Themes` داخل `~/.local/share/mb3d-rs` (وعلى Windows
`%APPDATA%\mb3d-rs`)، أيًّا كانت طريقة التثبيت. وهي تُستخدم إلى جانب
المشحونة مع البرنامج وتحل محل الملف المشحون الذي يحمل الاسم نفسه.

التالي: [البدء](https://github.com/thr32423/mb3d-rs/blob/master/GETTING_STARTED.md).
