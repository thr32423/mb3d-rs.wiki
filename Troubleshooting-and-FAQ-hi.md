# समस्या निवारण और FAQ

<!-- languages:start -->
[[English|Troubleshooting-and-FAQ]] · [[Deutsch|Troubleshooting-and-FAQ-de]] · [[Español|Troubleshooting-and-FAQ-es]] · [[Français|Troubleshooting-and-FAQ-fr]] · [[Bahasa Indonesia|Troubleshooting-and-FAQ-id]] · [[Italiano|Troubleshooting-and-FAQ-it]] · [[Nederlands|Troubleshooting-and-FAQ-nl]] · [[Polski|Troubleshooting-and-FAQ-pl]] · [[Português|Troubleshooting-and-FAQ-pt]] · [[Kaszëbsczi|Troubleshooting-and-FAQ-csb]] · [[العربية|Troubleshooting-and-FAQ-ar]] · [[اردو|Troubleshooting-and-FAQ-ur]] · **हिन्दी** · [[日本語|Troubleshooting-and-FAQ-ja]] · [[한국어|Troubleshooting-and-FAQ-ko]] · [[简体中文|Troubleshooting-and-FAQ-zh-CN]] · [[繁體中文|Troubleshooting-and-FAQ-zh-TW]]
<!-- languages:end -->

## नए फ़ॉर्मूलों वाला पहला रेंडर धीमा है

उन फ़ॉर्मूलों के लिए ग्राफ़िक्स कार्ड के शेडर पहले रेंडर पर कंपाइल होते
हैं; पंक्ति में बचे समय के साथ *शेडर कंपाइल हो रहे हैं* लिखा होता है, और
इस बीच प्रोसेसर रेंडर करता है। उन्हीं फ़ॉर्मूलों के बाद के रेंडर तुरंत
शुरू होते हैं (ड्राइवर कंपाइल किए गए शेडर रखता है)।

## Windows कहता है "Windows protected your PC"

*More info* ▸ *Run anyway* पर क्लिक करें। प्रोग्राम किसी सशुल्क
प्रमाणपत्र से हस्ताक्षरित नहीं है; इसे खुद कैसे जाँचें, यह README में है:
[क्या इसे चलाना सुरक्षित है?](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.hi.md#is-it-safe-to-run-check-it-yourself)।

## macOS कहता है कि प्रोग्राम ख़राब है या खोला नहीं जा सकता

अनपैक किए गए फ़ोल्डर में एक बार `xattr -dr com.apple.quarantine .` चलाएँ (देखें
[[इंस्टॉल करना|Installing-hi]])।

## चित्र Mandelbulb3D से थोड़ा अलग दिखता है

एक जैसी संरचनाएँ, बिट-दर-बिट समान नहीं: MB3D 80-बिट प्रिसिज़न में गणना करता था,
यह प्रोग्राम 64-बिट में, और ग्राफ़िक्स कार्ड सिंगल प्रिसिज़न में (गहरे
ज़ूम अपने आप डबल पर चले जाते हैं)। Monte Carlo और MutaGen अपनी
यादृच्छिक संख्याएँ इस्तेमाल करते हैं।

## "Not calculated: … memory"

चित्र खाली मेमोरी में नहीं समाता। **बड़ा रेंडर** (टूल टैब)
इसकी गणना टाइलों में करता है जो एक-एक करके सहेजी जाती हैं, पूरा चित्र रखे बिना,
कई कंप्यूटरों पर भी।

## प्रकाश व्यवस्था बदलना धीमा है / परावर्तन गायब हो जाते हैं

0.2.64 से प्रकाश के बदलाव तुरंत दिखते हैं और परावर्तन एक पल बाद अपने आप
वापस आ जाते हैं; देखें [[प्रकाश व्यवस्था का कार्यप्रवाह|Lighting-workflow-hi]]।

## स्वार्म के कंप्यूटर बेकार बैठे रहते हैं

देखें [[स्वार्म सेटअप|Swarm-setup-hi]] ▸ *अगर यह काम न करे*।

## मेरे अधूरे रेंडर, सेटिंग, फ़ॉर्मूले कहाँ हैं?

देखें [[इंस्टॉल करना|Installing-hi]] ▸ *आपकी फ़ाइलें कहाँ हैं*।

## कुछ और

[इश्यू](https://github.com/thr32423/mb3d-rs/issues) में खोजें या एक नया खोलें, अपने सिस्टम,
mb3d-rs संस्करण (विंडो का शीर्षक) और, अगर आप साझा कर सकें तो, पैरामीटर फ़ाइल के साथ।
