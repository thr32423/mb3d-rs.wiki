# مسائل کا حل اور FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · **اردو** · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## نئے فارمولوں کے ساتھ پہلا رینڈر سست ہے

ان فارمولوں کے لیے گرافکس کارڈ کے شیڈرز پہلے رینڈر پر کمپائل ہوتے ہیں؛ سطر
باقی وقت کے ساتھ *شیڈرز کمپائل ہو رہے ہیں* بتاتی ہے، اور اس دوران پروسیسر
رینڈر کرتا ہے۔ انہی فارمولوں کے بعد کے رینڈرز فوراً شروع ہوتے ہیں (ڈرائیور
کمپائل شدہ شیڈرز رکھ لیتا ہے)۔

## Windows کہتا ہے "Windows protected your PC"

*More info* ▸ *Run anyway* پر کلک کریں۔ پروگرام کسی ادائیگی والے سرٹیفکیٹ سے
دستخط شدہ نہیں؛ اسے خود کیسے جانچیں، یہ README میں ہے:
[کیا اسے چلانا محفوظ ہے؟](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ur.md#is-it-safe-to-run-check-it-yourself)۔

## macOS کہتا ہے کہ پروگرام خراب ہے یا کھولا نہیں جا سکتا

کھلے ہوئے فولڈر میں ایک بار `xattr -dr com.apple.quarantine .` چلائیں (دیکھیں
[[انسٹال کرنا|Installing-ur]])۔

## تصویر Mandelbulb3D سے تھوڑی مختلف دکھتی ہے

ایک جیسی ساختیں، بٹ بہ بٹ یکساں نہیں: MB3D نے 80-bit پریسیژن میں حساب کیا،
یہ پروگرام 64-bit میں، اور گرافکس کارڈ سنگل پریسیژن میں (گہرے زوم خود ہی ڈبل
پر چلے جاتے ہیں)۔ Monte Carlo اور MutaGen اپنے بے ترتیب اعداد استعمال کرتے ہیں۔

## "Not calculated: … memory"

تصویر خالی میموری میں نہیں سماتی۔ **بڑا رینڈر** (اوزار ٹیب) اس کا حساب ٹائلوں
میں کرتا ہے جو ایک ایک کر کے محفوظ ہوتی ہیں، پوری تصویر رکھے بغیر، کئی
کمپیوٹرز پر بھی۔

## روشنی کاری بدلنا سست ہے / عکس غائب ہو جاتے ہیں

0.2.64 سے روشنی کاری کی تبدیلیاں فوراً نظر آتی ہیں اور عکس ایک لمحے بعد خود
واپس آ جاتے ہیں؛ دیکھیں [[روشنی کاری کا طریقۂ کار|Lighting-workflow-ur]]۔

## سوارم میں کمپیوٹر فارغ بیٹھے رہتے ہیں

دیکھیں [[سوارم کی ترتیب|Swarm-setup-ur]] ▸ *اگر یہ کام نہ کرے*۔

## میرے نامکمل رینڈرز، ترتیبات، فارمولے کہاں ہیں؟

دیکھیں [[انسٹال کرنا|Installing-ur]] ▸ *آپ کی فائلیں کہاں ہیں*۔

## کچھ اور

[issues](https://github.com/thr32423/mb3d-rs/issues) میں تلاش کریں یا نیا کھولیں، اپنے سسٹم، mb3d-rs
کے ورژن (ونڈو کا عنوان) اور اگر شیئر کر سکیں تو پیرامیٹر فائل کے ساتھ۔
