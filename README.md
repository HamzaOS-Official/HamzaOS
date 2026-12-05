<div align="center">

<img src="profile/HamzaOS-profile-picture.png" width="140" alt="HamzaOS">

# HamzaOS

**نظام تشغيل بنواة مكتوبة من الصفر · An operating system with a kernel written from scratch**

[العربية](#العربية) · [English](#english) · [الموقع / Website](https://hamzajabbaros.github.io/) · [التحميل / Download](../../releases/latest)

</div>

![HamzaOS desktop](screenshots/desktop.png)

---

<div dir="rtl">

## العربية

HamzaOS نظام تشغيل مستقل، نواته مكتوبة من الصفر بلغتَي C والتجميع (Assembly)، فهو ليس مبنيًا على لينكس ولا على ويندوز.
صمّمه وكتبه **حمزه جبار حسين الباجلان** من العراق.

### ما الذي يحويه النظام؟

- **نواة 64 بت خاصة** تعمل على جميع أنوية المعالج، مع ذاكرة محمية وعزل للبرامج.
- **الأقراص:** NVMe و SATA وذاكرات USB والأقراص الخارجية.
- **سطح مكتب عربي وإنجليزي** يدعم الكتابة من اليمين إلى اليسار، بنوافذ يمكن إلصاقها بحواف الشاشة، واختصارات لوحة المفاتيح.
- **مدير ملفات** بتبويبات، وبحث عربي ذكي لا يفرّق بين أشكال الهمزة والتاء المربوطة والألف المقصورة.
- **مراقب النظام** لأداء المعالج والذاكرة، وأداة لتنظيف القرص.
- **لقطات الشاشة** بزر Print Screen، وضغط الملفات وفكّها بصيغة ZIP، ونسخة احتياطية يومية تلقائية.
- **تحديث تلقائي:** عند وصل ذاكرة USB فيها إصدار أحدث، يعرض النظام التحديث، ويقرأ الأجزاء المتغيّرة فقط.
- **الصوت والفيديو** (MP3 و OGG و FLAC و WAV و WebM و MKV) تُفتح من مدير الملفات وتُشغَّل في المتصفح.
- **متصفح ويب** مبني على محرك Ladybird المفتوح المصدر، يشغّل الصوت والفيديو بصيغ Opus و Vorbis و FLAC و VP8 و VP9.
- **حارس حمزة:** يفحص ملفات النظام عند الإقلاع، ويكشف أي تلاعب ويصلحه.
- **توقيع رقمي** باسم **HamzaJabbarH101OS** على كل نسخة رسمية.

### المتطلبات

حاسوب شخصي بمعالج 64 بت (x86-64) يقلع بنظام **UEFI**، وذاكرة USB بسعة 4 غيغابايت أو أكثر.

### التثبيت على ذاكرة USB

1. حمّل أحدث إصدار من صفحة **Releases**، وفُكّ ضغطه، فتحصل على ملف `.img`.
2. افتح برنامج **Rufus**، واختر ذاكرة USB (سيُمسح كل ما عليها).
3. اضغط **SELECT** واختر ملف `.img`، ثم **START**، واختر **DD Image** إن سُئلت.
4. أعد تشغيل الحاسوب، وافتح قائمة الإقلاع، واختر ذاكرة USB بوضع UEFI.

للتثبيت على القرص الداخلي (يمسح ذلك القرص) اكتب في الطرفية `install-os`.

### حالة المشروع بصراحة

HamzaOS **قيد التطوير**. جُرّب على حاسوب حقيقي واحد وفي المحاكي QEMU.
لم يكتمل بعد: تعريف الشبكة اللاسلكية (Wi-Fi)، والصوت على بعض الأجهزة، وتشغيل فيديو MP4.
قد لا يعمل كل جهاز من أول مرة، وتقارير الأخطاء تساعد على إصلاحه.

### الترخيص

HamzaOS **ليس مفتوح المصدر**. يُسمح بتحميل النسخ الرسمية غير المعدّلة وتشغيلها للاستخدام الشخصي،
ويُمنع نسخه أو تعديله أو إعادة نشره أو بيعه إلا بإذن خطي. التفاصيل في ملف [LICENSE](LICENSE).
المكتبات الخارجية المستخدمة وتراخيصها مذكورة في [CREDITS.txt](CREDITS.txt) ومجلد [licenses](licenses).

### مقالات

- [HamzaOS: كيف يعمل، وكيف تثبّته، وما مواصفاته (مع الاختصارات وأوامر الطرفية)](articles/ar-about-hamzaos.md)
- [لماذا أبني نظام تشغيل من الصفر؟](articles/ar-why-from-scratch.md)

</div>

---

## English

HamzaOS is an independent operating system. Its kernel is written from scratch in C and Assembly — it is not based on Linux or Windows.
It is designed and written by **Hamza Jabbar Hussein Al-Bajlan** from Iraq.

### What is inside

- **Own 64-bit kernel** running on all CPU cores, with protected memory and isolated programs.
- **Storage:** NVMe, SATA, USB sticks and external drives.
- **Arabic and English desktop** with right-to-left text, window snapping and keyboard shortcuts.
- **File manager** with tabs and smart Arabic search that ignores the different forms of hamza, taa marbuta and alif maqsura.
- **System monitor** for CPU and memory, plus a disk cleanup tool.
- **Screenshots** with Print Screen, ZIP compression and extraction, and an automatic daily backup.
- **Automatic updates:** plug in a USB stick with a newer version and HamzaOS offers to update, reading only the parts that changed.
- **Audio and video files** (MP3, OGG, FLAC, WAV, WebM, MKV) open from the file manager and play in the browser.
- **Web browser** built on the open-source Ladybird engine, playing Opus, Vorbis, FLAC, VP8 and VP9 audio and video.
- **Hamza Guard:** checks system files at boot, detects tampering and repairs it.
- **Digital signature** named **HamzaJabbarH101OS** on every official release.

### Requirements

A 64-bit (x86-64) PC that boots with **UEFI**, and a USB stick of 4 GB or more.

### Install on a USB stick

1. Download the latest release from the **Releases** page and unzip it to get the `.img` file.
2. Open **Rufus** and pick the USB stick (everything on it will be erased).
3. Press **SELECT**, choose the `.img` file, then **START**, and pick **DD Image** if asked.
4. Restart the PC, open the boot menu and choose the USB stick in UEFI mode.

To install on the internal disk (this erases that disk), type `install-os` in the terminal.

### Honest status

HamzaOS is **in development**. It has been tested on one real computer and in the QEMU emulator.
Not finished yet: the Wi-Fi driver, sound on some machines, and MP4 video.
Not every computer will work on the first try; error reports help fix it.

### License

HamzaOS is **not open source**. You may download and run official, unmodified releases for personal use.
Copying, modifying, redistributing or selling it requires written permission. See [LICENSE](LICENSE).
Third-party libraries and their licenses are listed in [CREDITS.txt](CREDITS.txt) and the [licenses](licenses) folder.

### Articles

- [HamzaOS: how it works, how to install it, and what it needs (with shortcuts and terminal commands)](articles/en-about-hamzaos.md)
- [Why I am building an operating system from scratch](articles/en-why-from-scratch.md)

---

<div align="center">

© 2026 Hamza Jabbar Hussein Al-Bajlan (حمزه جبار حسين الباجلان). All rights reserved.

</div>
