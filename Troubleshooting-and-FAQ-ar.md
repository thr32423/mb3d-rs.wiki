# استكشاف الأخطاء والأسئلة الشائعة

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · **العربية** · [[اردو|Troubleshooting-and-FAQ-ur]] · [[हिन्दी|Troubleshooting-and-FAQ-hi]] · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## التصيير الأول بصيغ جديدة بطيء

تُترجم مظلّلات بطاقة الرسوميات لتلك الصيغ في التصيير
الأول؛ ويقول السطر *جارٍ ترجمة المظلّلات* مع الوقت المتبقي، ويصيّر
المعالج في الأثناء. والتصييرات اللاحقة بالصيغ نفسها تبدأ
فورًا (فمشغّل الرسوميات يحتفظ بالمظلّلات المترجَمة).

## يقول Windows "Windows protected your PC"

انقر *More info* ▸ *Run anyway*. فالبرنامج غير موقَّع بشهادة
مدفوعة؛ وطريقة التحقق منه بنفسك موجودة في README:
[هل تشغيله آمن؟](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ar.md#is-it-safe-to-run-check-it-yourself).

## يقول macOS إن البرنامج تالف أو لا يمكن فتحه

شغّل `xattr -dr com.apple.quarantine .` مرة واحدة في المجلد المفكوك (انظر
[[التثبيت|Installing-ar]]).

## الصورة تبدو مختلفة قليلًا عن Mandelbulb3D

البنى نفسها، لكن ليست مطابقة بتًّا ببت: كان MB3D يحسب بدقة 80 بت،
وهذا البرنامج بدقة 64 بت، وبطاقة الرسوميات بالدقة المفردة (والتكبيرات
العميقة تنتقل إلى الدقة المزدوجة من تلقاء نفسها). وMonte Carlo وMutaGen يستخدمان
أعدادهما العشوائية الخاصة.

## "Not calculated: … memory"

الصورة لا تتسع لها الذاكرة الحرة. و**تصيير كبير** (تبويب «الأدوات»)
يحسبها في بلاطات تُحفظ واحدة تلو الأخرى، دون الاحتفاظ بالصورة كلها،
وأيضًا على عدة حواسيب.

## تغيير الإضاءة بطيء / الانعكاسات تختفي

منذ 0.2.64 تظهر تغييرات الإضاءة فورًا وتعود الانعكاسات من
تلقاء نفسها بعد لحظة؛ انظر [[سير عمل الإضاءة|Lighting-workflow-ar]].

## الحواسيب في السرب تبقى خاملة

انظر [[إعداد السرب|Swarm-setup-ar]] ▸ *إذا لم يعمل*.

## أين تصييراتي غير المكتملة وإعداداتي وصيغي؟

انظر [[التثبيت|Installing-ar]] ▸ *أين توجد ملفاتك*.

## شيء آخر

ابحث في [المشكلات (issues)](https://github.com/thr32423/mb3d-rs/issues) أو افتح مشكلة جديدة، مع ذكر نظامك،
وإصدار mb3d-rs (في عنوان النافذة) وملف المعاملات إن كان بإمكانك مشاركته.
