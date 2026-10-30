# स्वार्म सेटअप

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · **हिन्दी** · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

कई कंप्यूटर एक साझा फ़ोल्डर के ज़रिए मिलकर एक चित्र, एनिमेशन या बैच रेंडर करते हैं।
प्रोग्राम कोई नेटवर्क कनेक्शन नहीं खोलता: साझा करने का काम फ़ोल्डर करता है।
README में सिंहावलोकन:
[कई कंप्यूटरों पर रेंडरिंग](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.hi.md#rendering-on-several-computers-the-swarm)।

## क़दम-दर-क़दम

1. **एक फ़ोल्डर बनाएँ जिसमें हर कंप्यूटर लिख सके**: NAS पर एक शेयर,
   Windows शेयर, Samba या NFS।
2. **Linux पर, इसे फ़ोल्डर के रूप में माउंट करें**, उदाहरण के लिए
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`।
   केवल फ़ाइल मैनेजर में खोला गया शेयर (`smb://…`) ऐसा फ़ोल्डर नहीं है जिसे
   प्रोग्राम इस्तेमाल कर सके।
3. **हर कंप्यूटर पर mb3d-rs का एक ही संस्करण इंस्टॉल करें।** दूसरे संस्करण वाला
   कंप्यूटर सूची में दिखता है लेकिन हिस्सा नहीं लेता।
4. **हर कंप्यूटर पर:** टूल टैब ▸ **स्वार्म**, साझा फ़ोल्डर चुनें (उसका
   पथ हर कंप्यूटर पर अलग हो सकता है), कंप्यूटर को एक नाम दें और
   **यह कंप्यूटर साझा करें** पर टिक करें।
5. उनमें से किसी पर भी **हमेशा की तरह रेंडर करें**: 3D गणना करें, बड़ा रेंडर, Monte Carlo,
   एनिमेशन मेकर या बैच। स्थिति पंक्ति साझेदारी दिखाती है, उदाहरण के
   लिए *kitchen-pc के साथ साझा: रेंडर 2 कंप्यूटरों में बाँटे जाते हैं*।

## कमांड लाइन पर

हर मददगार कंप्यूटर पर `mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc`,
फिर `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (या
`--swarm` के साथ `animate`, `batch`, `montecarlo`)। `mb3d swarm list FOLDER`
दिखाता है कि कौन शामिल है और जॉब कितने आगे हैं।

## अगर यह काम न करे

- **दूसरे कंप्यूटर बेकार बैठे रहते हैं:** जो कंप्यूटर Samba से फ़ोल्डर उपलब्ध कराता है
  और उसे खुद भी इस्तेमाल करता है, वह दूसरों को पुरानी सूची रखे रहने देता है।
  `/etc/samba/smb.conf` में `[global]` में `smb3 directory leases = no` और शेयर में
  `oplocks = no`, `level2 oplocks = no` सेट करें, Samba को फिर से शुरू करें
  (`sudo systemctl restart smb`) और दूसरे कंप्यूटरों पर शेयर को फिर से माउंट करें।
- **कोई कंप्यूटर सूची में है लेकिन कुछ नहीं लेता:** जाँचें कि वह वही
  संस्करण चला रहा है।
- **धीमा:** टाइलें पूरे इमेज बफ़र के रूप में जाती हैं (बहुत बड़े
  चित्रों के लिए सैकड़ों MB); तेज़ शेयर मदद करता है।
