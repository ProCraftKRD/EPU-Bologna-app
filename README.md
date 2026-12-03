<div align="center">

# EPU Bologna — بۆڵۆنیای EPU — بولونيا EPU

**Native Android Client for Erbil Polytechnic University (EPU) Student Portal**  
**ئەپی نەیتیڤی ئەندرۆید بۆ پۆرتاڵی قوتابییانی زانکۆی پۆلیتەکنیکی هەولێر**  
**تطبيق أندرويد أصلي لبوابة الطالب في جامعة أربيل التقنية (EPU)**

[![Latest Release](https://img.shields.io/github/v/release/ProCraftKRD/EPU-Bologna-app?label=Release&style=for-the-badge)](https://github.com/ProCraftKRD/EPU-Bologna-app/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9335)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ProCraftKRD/EPU-Bologna-app/releases)
[![Languages](https://img.shields.io/badge/Languages-%DA%A9%D9%88%D8%B1%D8%AF%DB%8C%20%7C%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9%20%7C%20English-blue?style=for-the-badge)](#-language-selection--هەڵبژاردنی-زمان--اختيار-اللغة)

### Language Selection / هەڵبژاردنی زمان / اختيار اللغة
[**کوردی (سۆرانی)**](#-کوردی-سۆرانی) · [**العربية**](#-العربية) · [**English**](#-english)

> **Note / تێبینی / ملاحظة:** This repository distributes compiled official releases and documentation. Source code is maintained privately by **ProCraftKRD (Mohammed Sabir)**.  
> Official APK releases are signed exclusively with certificate SHA-256:  
> `E1:53:A0:42:D8:74:2D:8F:C4:D9:D7:79:FB:42:AA:80:49:08:67:61:78:AB:81:18:55:CB:51:ED:96:B3:EA:6F`

</div>

---

<a name="-کوردی-سۆرانی"></a>
## کوردی (سۆرانی)

### ناساندنی ئەپەکە
**بۆڵۆنیای EPU (EPU Bologna)** ئەپێکی خێرا، سەلامەت و مۆدێرنە بۆ مۆبایلی ئەندرۆید (Android 8.0 و سەرووتر)، کە تایبەت دروستکراوە بۆ قوتابییانی **زانکۆی پۆلیتەکنیکی هەولێر** تا بە شێوەیەکی زۆر ئاسانتر لە ماڵپەڕی `bologna.epu.edu.iq` سەیری نمرە، بابەت، ئامادەنەبوون، خشتەی تاقیکردنەوەکان و ئەنجامی کۆتایی بکەن.

> ئەم ئەپە پڕۆژەیەکی سەربەخۆیە لەلایەن **Mohammed Sabir (ProCraftKRD)** و ئەپی فەرمیی زانکۆ نییە؛ تەنها ئەو زانیارییانە پیشان دەدات کە لە هەژماری خۆتدا لە پۆرتاڵی زانکۆ بەردەستن.

### ئەپەکە چۆن کار دەکات؟
1. **چوونەژوورەوەی ڕاستەوخۆ و پارێزراو:** لە ڕێگەی وێبگەڕی ناو ئەپ یان Chrome یان دانانی `ECTSSESSID` دەچیتە ناو هەژماری زانکۆیی خۆت (`@epu.edu.iq`)؛ هەموو پەیوەندییەک ڕاستەوخۆ بە HTTPS لە نێوان مۆبایلەکەت و `bologna.epu.edu.iq` ئەنجام دەدرێت (بێ هیچ سێرڤەرێکی ناوەندیی).
2. **شیکردنەوە و هەڵگرتنی ناوخۆیی:** ئەپەکە لاپەڕەکانی پۆرتاڵ دەخوێنێتەوە، ڕێکیاندەخاتە ناو ڕووکارێکی مۆبایلی پاک و لەسەر ئامێرەکەت بە کۆدکردنی **Android Keystore AES-256-GCM** پاشەکەوتیان دەکات تا هەمیشە بە ئۆفلاینیش بکرێنەوە.
3. **چاودێریی خۆکاری نمرە و ئامادەنەبوون:** ئەگەر ئاگادارکردنەوەکانی پاشبنەما چالاک بن، WorkManager لە پاشبنەمادا بەپێی کاتی هەڵبژێردراو (١٥ خولەک بۆ ٣ کاتژمێر) پشکنین بۆ گۆڕانکاریی نمرە و کاتژمێرەکانی ئامادەنەبوون دەکات و دەستبەجێ ئاگادارت دەکاتەوە — تەنانەت ئەگەر زمانی ئەپەکەش بگۆڕیت، بەراوردکردنی ژمارەکان هەڵە ناکات و ئاگادارکردنەوەی دووبارە نادات.

### سوود و تایبەتمەندییەکانی ئەپەکە بە بەراورد بە ماڵپەڕ
- **کردنەوەی خێرای ئۆفلاین و بێ شاشەی بەتاڵ:** داتای پاشەکەوتکراو دەستبەجێ پیشان دەدرێت لە کاتی کردنەوەدا و نوێکارییەکان بە هێمنی و دانە-دانە نوێ دەکرێنەوە، تەنانەت کاتێک ئینتەرنێت خاوە یان نییە.
- **ئاگادارکردنەوەی دەستبەجێی نمرەکان:** پێویست ناکات هەموو کاتژمێرێک ماڵپەڕەکە بکەیتەوە؛ هەر گۆڕانکارییەک لە نمرەی چالاکییەکان، کۆی نمرە، یان ئامادەنەبوون یەکسەر وەک نۆتیفیکەیشن دێتە سەر شاشە لەگەڵ مێژووی وردی گۆڕانکارییەکان.
- **ڕووکارێکی گونجاو بۆ مۆبایل (Material 3):** لە جیاتی خشتەی ورد و `iframe`ـی قورسی ماڵپەڕ، دەتوانیت داتاکان بە شێوازی **کارت، تۆڕ (Grid)، یان خشتە** ببینیت لەگەڵ پشتگیریی تەواوی RTL و Bidi.
- **سێ زمان و ڕێکخستنی خودکار:** پشتگیریی تەواوی **کوردی (سۆرانی)**، **عەرەبی**، و **ئینگلیزی** دەکات، لەگەڵ هاوکاتکردنی زمانی وێبسایتەکە و گۆڕینی ناوی قوتابی، زانکۆ و بەش بەپێی زمانە هەڵبژێردراوەکە.
- **چاودێریی وردی ئامادەنەبوون (سنووری ٨ کاتژمێر):** ڕێژەی ئامادەنەبوون، کاتژمێری ماوە پێش ئاگادارکردنەوەی یەکەم و کۆتایی و دوورخستنەوە بە ڕوونی پیشان دەدات.
- **چاپکردن و پاشەکەوتکردنی فەرمیی ئەنجامی کۆتایی (PDF):** ڕاستەوخۆ فۆرماتی فەرمیی `FinalDegree.php` (لۆگۆی زانکۆ و وەزارەت، واتەرمارک، خشتەی نمرە و پێوەری بۆڵۆنیا) دەهێنێت و بە یەک کرتە چاپ یان PDF دەکات.
- **ئاسایش و پاراستنی تایبەتمەندی:** قفڵی پەنجەمۆر / ڕوخسار / PIN، ڕێگری لە سکرینشۆت و پیشاندان لە Recents (`FLAG_SECURE`)، کۆدکردنی ناوخۆیی و بێ هیچ ڕیکلام و شوێنپێهەڵگرێک.
- **دۆزینەوەی کێشەی کوژاندنەوەی مۆبایل (Xiaomi/Samsung/Honor/...):** ڕێنمایی زیرەک بۆ پاراستنی ئەپەکە لە کوژاندنەوەی پاشبنەما لەلایەن سیستەمی مۆبایلەوە.
- **تایبەتمەندیی ڕەنگ و ڕووکار:** ٦ ڕەنگی جیاواز (Material You، EPU Navy، AMOLED، Yin Yang، Emerald، Amethyst، Sunset) و دۆخی ڕووناک / تاریک.

### دابەزاندن و دامەزراندن
1. بچۆ بۆ بەشی [**Releases**](https://github.com/ProCraftKRD/EPU-Bologna-app/releases/latest) و فایلە **APK**ـەکەی وەشانی **`v1.0.0`** دابەزێنە.
2. مۆڵەتی دامەزراندن لە سەرچاوەی نەناسراو بدە ئەگەر داوای کرد و ئەپەکە دابمەزرێنە.
3. دڵنیابە لە پشکنینی **SHA-256**ـی واژۆی فەرمی ئەگەر ویستت ڕەسەنایەتی فایلەکە پشتڕاست بکەیتەوە.

---

<a name="-العربية"></a>
## العربية

### نظرة عامة
تطبيق **بولونيا EPU (EPU Bologna)** هو عميل أندرويد أصلي سريع وآمن (يدعم Android 8.0 فأحدث)، صُمّم خصيصاً لطلبة **جامعة أربيل التقنية (EPU)** لتقديم تجربة استخدام سلسة وموثوقة للوصول إلى الدرجات، المواد الدراسية، الغيابات، الامتحانات، والنتائج النهائية بشكل أسرع وأكثر وضوحاً من استخدام موقع `bologna.epu.edu.iq` عبر متصفح الهاتف.

> هذا التطبيق مشروع مستقل من تطوير **Mohammed Sabir (ProCraftKRD)** وليس تطبيقاً رسمياً صادراً عن الجامعة؛ يعرض التطبيق فقط بياناتك المتاحة داخل بوابة الطالب الخاصة بك.

### كيف يعمل التطبيق؟
1. **تسجيل دخول مباشر ومشفر:** تسجّل الدخول بحسابك الجامعي (`@epu.edu.iq`) عبر المتصفح المدمج أو Chrome أو بلصق رمز الجلسة `ECTSSESSID`. جميع الطلبات تتم مباشرة عبر HTTPS إلى `bologna.epu.edu.iq` دون أي خادم وسيط.
2. **معالجة وتخزين محلي آمن:** يقوم التطبيق بتحليل صفحات البوابة وتخزينها محلياً داخل قاعدة بيانات Room وتفضيلات محمية بتشفير **Android Keystore AES-256-GCM**، مما يسمح بعرض بياناتك فوراً حتى عند انقطاع الإنترنت.
3. **مراقبة الدرجات والغيابات في الخلفية:** عبر WorkManager، يفحص التطبيق تحديثات الدرجات والغيابات تلقائياً حسب الجدول الذي تختاره (من ١٥ دقيقة حتى ٣ ساعات)، ويقارن الأرقام والترتيب بدقة لمنع الإشعارات الوهمية عند تغيير لغة التطبيق.

### مزايا التطبيق مقارنة بالموقع الإلكتروني
- **فتح فوري بدون انتظار أو شاشة فارغة:** يعرض التطبيق البيانات المحفوظة فوراً عند الفتح، ويحدّث العناصر المتغيرة بسلاسة وتدريجياً في الخلفية دون تجميد الواجهة.
- **تنبيهات فورية عند نزول أو تعديل أي درجة:** لا حاجة لإعادة تحميل الموقع باستمرار؛ يصلك إشعار فوري عند أي تغيير في تقييمات المواد أو المجموع أو ساعات الغياب مع سجل كامل للتغييرات.
- **واجهة أندرويد أصلية (Material 3):** تستبدل الجداول المصغّرة وإطارات `iframe` المعقدة بعروض مرنة (**بطاقات، شبكة، وجدول**) مع دعم كامل للغة العربية والكردية (RTL) والنصوص ثنائية الاتجاه.
- **ثلاث لغات مع مزامنة لغة الموقع:** تبديل كامل بين **الكردية السورانية** و**العربية** و**الإنجليزية** مع مزامنة لغة البوابة وتحديث عرض اسم الطالب والكلية والقسم تلقائياً.
- **تتبع دقيق لحد الغيابات (٨ ساعات):** يوضح الساعات المتبقية قبل الإنذار الأول والنهائي والحرمان من المادة بشكل بصري مباشر.
- **طباعة وحفظ النتائج النهائية الرسمية كـ PDF:** يجلب التصميم الرسمي لصفحة `FinalDegree.php` (الشعارات، العلامة المائية، ومقياس الدرجات) ويفتحه مباشرة في نافذة الطباعة/PDF في أندرويد.
- **أمان وخصوصية عالية:** قفل بالبصمة/الوجه/الرمز السري، حماية الشاشة ومنع التصوير في قائمة التطبيقات الحديثة (`FLAG_SECURE`)، تشفير محلي كامل، وخلوّ تام من الإعلانات أو التتبع.
- **توافق وحماية من القتل التلقائي في الخلفية:** إرشادات مدمجة مخصصة لأجهزة Xiaomi / POCO وSamsung وOPPO وHuawei لمنع النظام من إيقاف إشعارات الدرجات.
- **سمات متعددة ومظهر مريح:** دعم Material You الديناميكي بالإضافة إلى سمات مخصصة (EPU Navy، AMOLED، Yin Yang، Emerald، Amethyst، Sunset).

### التحميل والتثبيت
1. انتقل إلى صفحة [**Releases**](https://github.com/ProCraftKRD/EPU-Bologna-app/releases/latest) وحمّل ملف **APK** للإصدار **`v1.0.0`**.
2. ثبّت التطبيق على جهازك (مع السماح بالتثبيت من هذا المصدر عند الطلب).
3. يمكنك التحقق من بصمة التوقيع **SHA-256** المذكورة في أعلى الصفحة للتأكد من أصالة الملف.

---

<a name="-english"></a>
## English

### Overview
**EPU Bologna** is a fast, native Jetpack Compose / Material 3 Android companion app (`iq.edu.epu.bologna`, Android 8.0+ / API 26–35) built for students at **Erbil Polytechnic University (EPU)** to view grades, registered modules, attendance/absence limits, exam schedules, final results, and university public statistics without fighting desktop-oriented web frames on mobile screens.

> **Disclaimer:** This is an independent utility developed by **Mohammed Sabir (ProCraftKRD)** and is not an official application of Erbil Polytechnic University. It displays only the academic data already accessible in your authenticated student portal (`bologna.epu.edu.iq`).

### How It Works
1. **Direct Authenticated Portal Access:** Sign in via the in-app browser, Chrome Custom Tabs, or a session cookie (`ECTSSESSID` / `PHPSESSID`), with built-in handling for Cloudflare verification checks. All student portal traffic goes strictly over HTTPS directly between your phone and `bologna.epu.edu.iq`—with zero intermediary servers.
2. **Encrypted Local-First Storage:** Portal pages are parsed cleanly on-device and cached in WAL-mode Room storage alongside **Android Keystore AES-256-GCM** encryption for session tokens and payloads (`allowBackup="false"`, `usesCleartextTraffic="false"`).
3. **Smart Cross-Language Grade Diff & Background Monitoring:** When background alerts are enabled, `WorkManager` periodically checks `displaydegrees.php` (configurable from 15 minutes to 3 hours) and compares module assessment values and totals across language changes (Kurdish Sorani / Arabic / English) to trigger notifications only for genuine score or absence changes.

### Advantages Over Using the Website in a Browser
- **Instant Cached Startup (No Blank Screens):** Opens straight into your saved grades, homepage summary, exams, and absence records—even offline or on unstable campus data—and morphs individual updated items smoothly once network sync finishes.
- **Automatic Grade & Absence Notifications:** Receive push-style local notifications the moment an activity score, total mark, or absence hour changes, backed by a dedicated change-history timeline with mark-as-read support.
- **True Mobile-Native UX (Material 3):** Replaces cramped `<iframe>` web layouts and tiny HTML tables with switchable **Table, Grid, and Card** views designed specifically for touch navigation.
- **Full Trilingual & RTL/Bidi Support:** Switch seamlessly between **Kurdish Sorani** (default), **Arabic**, and **English**, syncing the portal's own language and localized student/university headers without triggering false update alerts.
- **At-a-Glance 8-Hour Absence Tracking:** Clearly shows weekly hours, remaining hours before First Warning, Final Warning, and Drop limits per module.
- **One-Tap Official Final Results Print & PDF:** Renders the live `FinalDegree.php` official certificate layout (university & ministry headers, watermark, passed credits, and Bologna grading scale) straight into Android's Print / Save as PDF dialog.
- **Privacy & Security First:** Optional Biometric/PIN lock screen with configurable auto-lock delay, `FLAG_SECURE` screenshot/Recents hiding, Keystore encryption at rest, tamper/signature integrity verification, and zero ads or analytics trackers.
- **OEM Background Survival Guidance:** Built-in battery optimization & autostart diagnostics with direct settings shortcuts tailored for Xiaomi/HyperOS/MIUI, Samsung OneUI, ColorOS/Realme, Vivo, Huawei, and stock Android.
- **Customizable Themes & In-App Self-Updater:** Includes Dynamic Material You, EPU Navy, AMOLED, Yin Yang, Emerald, Amethyst, and Sunset palettes, plus direct update checking against GitHub Releases.

### Download & Installation
1. Open the [**Releases**](https://github.com/ProCraftKRD/EPU-Bologna-app/releases/latest) page and download the **`v1.0.0`** signed APK.
2. Allow installation from your browser/file manager if prompted.
3. Verify the APK signing certificate **SHA-256** digest listed at the top of this page to confirm authenticity.
