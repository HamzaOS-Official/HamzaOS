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

### الإصدار الأخير: H201 (26 كانون الأول 2026)

واجهة جديدة بالكامل: لوحات شفافة، وأيقونات وخلفية مرسومة لـ HamzaOS، ومدير ملفات بمجلدات ملوّنة، وإعدادات للفأرة ولوحة المفاتيح، وساعة تُضبط من الإنترنت، وتشفير للملفات، ومتصفح أسرع وأثبت.
هذه نسخة تجريبية بختم التجربة. [ما الجديد بالتفصيل](articles/hamzaos-h201.md) · [صفحة الإصدارات](../../releases)

![سطح مكتب HamzaOS H201](screenshots/desktop-h201.png)

### ما الذي يحويه النظام؟

- **نواة 64 بت خاصة** تعمل على جميع أنوية المعالج، مع ذاكرة محمية وعزل للبرامج.
- **الأقراص:** NVMe و SATA وذاكرات USB، وقراءة exFAT و NTFS، والكتابة على FAT32.
- **سطح مكتب عربي وإنجليزي** يدعم الكتابة من اليمين إلى اليسار، بنوافذ يمكن إلصاقها بحواف الشاشة، واختصارات لوحة المفاتيح.
- **مدير ملفات** بتبويبات، وبحث عربي ذكي لا يفرّق بين أشكال الهمزة والتاء المربوطة والألف المقصورة.
- **مراقب النظام** لأداء المعالج والذاكرة، وأداة لتنظيف القرص.
- **لقطات الشاشة** بزر Print Screen، وضغط الملفات وفكّها بصيغة ZIP، ونسخة احتياطية يومية تلقائية.
- **تحديث تلقائي:** عند وصل ذاكرة USB فيها إصدار أحدث، يعرض النظام التحديث، ويقرأ الأجزاء المتغيّرة فقط.
- **الصوت والفيديو** (MP3 و OGG و FLAC و WAV و WebM و MKV) تُفتح من مدير الملفات وتُشغَّل في المتصفح.
- **متصفح ويب** مبني على محرك Ladybird المفتوح المصدر، يشغّل الصوت والفيديو بصيغ Opus و Vorbis و FLAC و VP8 و VP9.
- **حارس حمزة:** يفحص ملفات النظام عند الإقلاع، ويكشف أي تلاعب ويصلحه.
- **توقيع رقمي** باسم **HamzaJabbarH101OS** للنسخ الرسمية. النسخ التجريبية (ومنها H201) تحمل ختم التجربة، ويعرض النظام نوع الختم بالأمر `verify`.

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

### أسئلة شائعة

**هل HamzaOS مبني على لينكس؟**
لا. لا يحتوي النظام على نواة لينكس ولا على أي ملف من ملفاتها (مثل `vmlinuz` أو `initrd`).
عند فتح ملف النظام تجد في قسم الإقلاع ملفين أساسيين كُتبا من الصفر:
محمّل الإقلاع `BOOTX64.EFI` بحجم 15 كيلوبايت تقريبًا، والنواة `KERNEL64.BIN` بحجم 810 كيلوبايت تقريبًا.

**إذا كانت النواة بهذا الصغر، فلماذا حجم ملف التحميل 260 ميغابايت؟**
لأن ملف التحميل صورة كاملة لذاكرة USB، وفيها مع النواة البرامجُ والخطوط وأكبرها متصفح الويب.
المتصفح مبني على محرك Ladybird المفتوح المصدر ومكتباته، وهي مذكورة مع تراخيصها في [CREDITS.txt](CREDITS.txt).
أما النواة ومحمّل الإقلاع والتعريفات ونظام الملفات ومكدّس الشبكة وسطح المكتب فمكتوبة من الصفر.

**ماذا يعني الرمز H201 في اسم الملف؟**
هو رقم الإصدار: الإصدار رقم 201 من HamzaOS. ولا علاقة له بأي لوحة أم أو جيل معيّن من المعالجات.

**على أي الحواسيب يعمل؟**
على الحواسيب الشخصية ذات المعالجات 64 بت من إنتل أو AMD، من أي جيل، إذا كانت تقلع بنظام UEFI،
وهو موجود في أغلب الحواسيب المصنوعة منذ نحو عام 2012.

**ماذا يوجد في ملفَي «Source code (zip)» و«Source code (tar.gz)» في صفحة الإصدارات؟**
يضيفهما GitHub تلقائيًا إلى كل إصدار، وفيهما ملفات هذه الصفحة فقط (الشرح والصور والمقالات والترخيص)،
وليس فيهما الشيفرة المصدرية للنظام، لأن HamzaOS ليس مفتوح المصدر.

**هل يعمل Wi-Fi؟**
ليس بعد. تعريف الشبكة اللاسلكية قيد التطوير ولم يكتمل. الاتصال بالإنترنت يعمل حاليًا عبر الشبكة السلكية (كابل).

**منذ متى يُطوَّر المشروع؟**
منذ عام 2023، ومرّ بأكثر من 160 إصدارًا متتاليًا.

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

### Latest release: H201 (26 December 2026)

A completely new interface: transparent panels, icons and wallpaper drawn for HamzaOS, a file manager with coloured folders, mouse and keyboard settings, a clock that sets itself from the internet, file encryption, and a faster, steadier browser.
This is a preview with the test seal. [What is new in detail](articles/hamzaos-h201.md) · [Releases page](../../releases)

### What is inside

- **Own 64-bit kernel** running on all CPU cores, with protected memory and isolated programs.
- **Storage:** NVMe, SATA and USB sticks; reads exFAT and NTFS, writes FAT32.
- **Arabic and English desktop** with right-to-left text, window snapping and keyboard shortcuts.
- **File manager** with tabs and smart Arabic search that ignores the different forms of hamza, taa marbuta and alif maqsura.
- **System monitor** for CPU and memory, plus a disk cleanup tool.
- **Screenshots** with Print Screen, ZIP compression and extraction, and an automatic daily backup.
- **Automatic updates:** plug in a USB stick with a newer version and HamzaOS offers to update, reading only the parts that changed.
- **Audio and video files** (MP3, OGG, FLAC, WAV, WebM, MKV) open from the file manager and play in the browser.
- **Web browser** built on the open-source Ladybird engine, playing Opus, Vorbis, FLAC, VP8 and VP9 audio and video.
- **Hamza Guard:** checks system files at boot, detects tampering and repairs it.
- **Digital signature** named **HamzaJabbarH101OS** for official releases. Previews (H201 included) carry the test seal; the `verify` command shows which one you have.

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

### Frequently asked questions

**Is HamzaOS based on Linux?**
No. It contains no Linux kernel and none of its files (such as `vmlinuz` or `initrd`).
The boot partition holds two main files written from scratch: the boot loader `BOOTX64.EFI` (about 15 KB)
and the kernel `KERNEL64.BIN` (about 810 KB).

**If the kernel is that small, why is the download 260 MB?**
The download is a full USB disk image. Besides the kernel it holds the programs and fonts, and the largest part is the web browser.
The browser is built on the open-source Ladybird engine and its libraries, listed with their licenses in [CREDITS.txt](CREDITS.txt).
The kernel, boot loader, drivers, file system, network stack and desktop are written from scratch.

**What does H201 in the file name mean?**
It is the version number: release 201 of HamzaOS. It has nothing to do with any motherboard or processor generation.

**Which computers does it run on?**
64-bit PCs with Intel or AMD processors of any generation that boot with UEFI,
which most PCs made since about 2012 do.

**What is in "Source code (zip)" and "Source code (tar.gz)" on the releases page?**
GitHub adds them to every release automatically. They hold only the files of this page (description, pictures, articles and license),
not the source code of the system, because HamzaOS is not open source.

**Does Wi-Fi work?**
Not yet. The Wi-Fi driver is in development and not finished. Internet works today over wired (cable) networking.

**How long has it been in development?**
Since 2023, through more than 160 successive releases.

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
