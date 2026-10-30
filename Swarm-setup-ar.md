# إعداد السرب

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · **العربية** · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

عدة حواسيب تصيّر معًا صورة واحدة أو تحريكًا أو دفعة عبر
مجلد مشترك. لا يفتح البرنامج أي اتصال شبكي: فالمجلد هو الذي يتولى
المشاركة. نظرة عامة في README:
[التصيير على عدة حواسيب](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ar.md#rendering-on-several-computers-the-swarm).

## خطوة بخطوة

1. **أنشئ مجلدًا يستطيع كل حاسوب الكتابة فيه**: مشاركة على NAS، أو
   مشاركة Windows، أو Samba، أو NFS.
2. **على Linux، اربطه (mount) مجلدًا**، على سبيل المثال
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   فالمشاركة المفتوحة في مدير الملفات فقط (`smb://…`) ليست مجلدًا
   يستطيع البرنامج استخدامه.
3. **ثبّت الإصدار نفسه من mb3d-rs على كل حاسوب.** والحاسوب الذي عليه
   إصدار آخر يظهر في القائمة لكنه لا يشارك.
4. **على كل حاسوب:** تبويب «الأدوات» ▸ **السرب**، واختر المجلد المشترك (وقد
   يختلف مساره من حاسوب لآخر)، وأعطِ الحاسوب اسمًا وفعّل
   **مشاركة هذا الحاسوب**.
5. **صيّر كالمعتاد** على أيٍّ منها: «احسب ثلاثي الأبعاد»، أو «تصيير كبير»، أو Monte Carlo،
   أو «صانع التحريك»، أو دفعة. ويبيّن سطر الحالة المشاركة، على
   سبيل المثال *المشاركة مع kitchen-pc: تُقسم التصييرات بين الحواسيب الـ 2*.

## في سطر الأوامر

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` على كل حاسوب مساعد،
ثم `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (أو
`animate` أو `batch` أو `montecarlo` مع `--swarm`). والأمر `mb3d swarm list FOLDER`
يبيّن من في السرب وإلى أين وصلت المهام.

## إذا لم يعمل

- **الحواسيب الأخرى تبقى خاملة:** الحاسوب الذي يقدّم المجلد عبر Samba
  ويستخدمه بنفسه يجعل الآخرين يحتفظون بقائمة قديمة. في
  `/etc/samba/smb.conf` اضبط `smb3 directory leases = no` في `[global]`
  و`oplocks = no` و`level2 oplocks = no` في قسم المشاركة، وأعد تشغيل Samba
  (`sudo systemctl restart smb`) واربط المشاركة من جديد على الحواسيب الأخرى.
- **حاسوب يظهر في القائمة لكنه لا يأخذ شيئًا:** تحقق من أنه يشغّل الإصدار
  نفسه.
- **بطء:** تنتقل البلاطات مخازنَ صور كاملة (مئات الميغابايتات للصور
  الكبيرة جدًا)؛ والمشاركة السريعة تساعد.
