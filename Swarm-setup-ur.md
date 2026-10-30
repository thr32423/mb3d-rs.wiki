# سوارم کی ترتیب

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · **اردو** · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

کئی کمپیوٹر ایک مشترکہ فولڈر کے ذریعے مل کر ایک تصویر، اینیمیشن یا بیچ رینڈر
کرتے ہیں۔ پروگرام کوئی نیٹ ورک کنکشن نہیں کھولتا: اشتراک فولڈر کرتا ہے۔
README میں جائزہ:
[کئی کمپیوٹرز پر رینڈرنگ](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ur.md#rendering-on-several-computers-the-swarm)۔

## قدم بہ قدم

1. **ایک فولڈر بنائیں جس میں ہر کمپیوٹر لکھ سکے**: NAS پر شیئر، Windows
   شیئر، Samba یا NFS۔
2. **Linux پر اسے فولڈر کے طور پر ماؤنٹ کریں**، مثلاً
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`۔
   جو شیئر صرف فائل مینیجر میں کھولا گیا ہو (`smb://…`) وہ ایسا فولڈر نہیں
   جسے پروگرام استعمال کر سکے۔
3. **ہر کمپیوٹر پر mb3d-rs کا ایک ہی ورژن انسٹال کریں۔** کسی دوسرے ورژن والا
   کمپیوٹر فہرست میں نظر آتا ہے لیکن حصہ نہیں لیتا۔
4. **ہر کمپیوٹر پر:** اوزار ٹیب ▸ **سوارم**، مشترکہ فولڈر چنیں (اس کا راستہ
   ہر کمپیوٹر پر مختلف ہو سکتا ہے)، کمپیوٹر کو ایک نام دیں اور
   **یہ کمپیوٹر شیئر کریں** پر نشان لگائیں۔
5. **معمول کے مطابق رینڈر کریں** ان میں سے کسی پر بھی: 3D حساب کریں، بڑا رینڈر،
   Monte Carlo، اینیمیشن ساز یا بیچ۔ اسٹیٹس لائن اشتراک دکھاتی ہے، مثلاً
   *kitchen-pc کے ساتھ اشتراک: رینڈرز 2 کمپیوٹرز میں بٹے ہوئے ہیں*۔

## کمانڈ لائن پر

ہر مددگار کمپیوٹر پر `mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc`،
پھر `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (یا
`--swarm` کے ساتھ `animate`، `batch`، `montecarlo`)۔ `mb3d swarm list FOLDER`
دکھاتا ہے کہ کون شامل ہے اور کام کہاں تک پہنچے ہیں۔

## اگر یہ کام نہ کرے

- **دوسرے کمپیوٹر فارغ بیٹھے رہتے ہیں:** جو کمپیوٹر Samba سے فولڈر فراہم کرتا ہے
  اور خود بھی اسے استعمال کرتا ہے، وہ دوسروں کو پرانی فہرست رکھنے دیتا ہے۔
  `/etc/samba/smb.conf` میں `[global]` کے اندر `smb3 directory leases = no` اور
  شیئر میں `oplocks = no`، `level2 oplocks = no` لکھیں، Samba دوبارہ شروع کریں
  (`sudo systemctl restart smb`) اور دوسرے کمپیوٹرز پر شیئر دوبارہ ماؤنٹ کریں۔
- **کمپیوٹر فہرست میں ہے لیکن کچھ نہیں لیتا:** جانچیں کہ وہ وہی ورژن چلا رہا ہے۔
- **سست:** ٹائلیں پورے تصویری بفرز کی صورت میں منتقل ہوتی ہیں (بہت بڑی تصاویر
  کے لیے سینکڑوں MB)؛ تیز شیئر مدد کرتا ہے۔
