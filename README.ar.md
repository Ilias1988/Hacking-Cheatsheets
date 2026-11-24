# 🔴 Hacking Cheatsheets — النسخة العربية

[🇬🇧 English](README.md) • [🇬🇷 Ελληνικά](README.el.md) • [🇹🇷 Türkçe](README.tr.md) • [🇮🇹 Italiano](README.it.md) • [🇩🇪 Deutsch](README.de.md) • [🇷🇺 Русский](README.ru.md) • [🇫🇷 Français](README.fr.md) • [🇪🇸 Español](README.es.md) • [🇵🇹 Português (Portugal)](README.pt.md) • [🌐 العربية](README.ar.md) • [🇨🇳 简体中文](README.zh-CN.md) • [🇳🇴 Norsk (Bokmål)](README.nb.md)

أدلة عملية لاختبار الاختراق والأمن الدفاعي وتمارين CTF وأدوات الأمن السيبراني. تجمع هذه الصفحة ترجمات جميع المستندات الـ127 في 77 مجلدًا موضوعيًا، انطلاقًا من النسخة الإنجليزية.

## 📚 مسرد DaySec للأمن السيبراني

يمكنك الرجوع إلى [مسرد DaySec للأمن السيبراني](https://daysec.org/glossary/) أثناء قراءة الأدلة المختصرة أو نشرات الثغرات الأمنية. يضم المسرد 172 مصطلحًا باللغة الإنجليزية، منها CVE وCVSS وCSP وJWT. يمكنك البحث بالاختصار أو بالاسم الكامل، أو التصفية حسب الموضوع، أو تصفح الفهرس الأبجدي.

## 📋 فهرس الأقسام

- [منهجية الهجوم (Kill Chain)](#category-01)
- [الفريق الأزرق والأمن الدفاعي](#category-02)
- [أمن الحوسبة السحابية](#category-03)
- [أمن تطبيقات الهواتف المحمولة](#category-04)
- [أمن الحاويات](#category-05)
- [الهندسة الاجتماعية](#category-06)
- [قوالب التقارير](#category-07)
- [استخبارات المصادر المفتوحة (OSINT)](#category-08)
- [اختبار اختراق الشبكات](#category-09)
- [أدلة مسابقات CTF](#category-10)
- [أمن إنترنت الأشياء](#category-11)
- [أطر استغلال الثغرات](#category-12)
- [الاستطلاع والفحص](#category-13)
- [اختبار تطبيقات الويب](#category-14)
- [فحص كلمات المرور واستعادتها](#category-15)
- [تحليل الشبكات](#category-16)
- [مكافآت اكتشاف الثغرات](#category-17)
- [مجموعة الحمولات (Payloads)](#category-18)
- [ثغرات الويب](#category-19)
- [تقنيات الهجوم المتقدمة](#category-20)
- [البحث المتقدم وOSINT](#category-21)
- [تصعيد الصلاحيات](#category-22)
- [الأدلة الجنائية الرقمية](#category-23)
- [الهندسة العكسية](#category-24)
- [أمن شبكات WiFi](#category-25)
- [Active Directory](#category-26)
- [الموارد](#category-27)

<a id="category-01"></a>
## منهجية الهجوم (Kill Chain)

- [🚪 المرحلة 1: الوصول الأولي (Initial Access)](Attack-Methodology/translations/01-Initial-Access.ar.md)
- [🔍 المرحلة 2: الاكتشاف وحصر المعلومات (Discovery / Enumeration)](Attack-Methodology/translations/02-Enumeration.ar.md)
- [⬆️ المرحلة 3: تصعيد الصلاحيات (Privilege Escalation)](Attack-Methodology/translations/03-Privilege-Escalation.ar.md)
- [➡️ المرحلة 4: الحركة الجانبية (Lateral Movement)](Attack-Methodology/translations/04-Lateral-Movement.ar.md)
- [🔒 المرحلة 5: ترسيخ الوصول (Persistence)](Attack-Methodology/translations/05-Persistence.ar.md)
- [🛡️ المرحلة 6: تفادي الدفاعات (Defense Evasion)](Attack-Methodology/translations/06-Defense-Evasion.ar.md)
- [🎯 المرحلة 7: تنفيذ الأهداف (Actions on Objectives)](Attack-Methodology/translations/07-Actions-Objectives.ar.md)
- [🎯 منهجية الهجوم — سلسلة الهجوم (Kill Chain)](Attack-Methodology/translations/README.ar.md)

<a id="category-02"></a>
## الفريق الأزرق والأمن الدفاعي

- [🚨 مرجع الاستجابة للحوادث](Blue-Team/translations/Incident-Response.ar.md)
- [📊 مرجع تحليل السجلات](Blue-Team/translations/Log-Analysis.ar.md)
- [📈 مرجع الكشف باستخدام SIEM](Blue-Team/translations/SIEM-Detection.ar.md)
- [🎯 مرجع صيد التهديدات](Blue-Team/translations/Threat-Hunting.ar.md)
- [🔒 مرجع تحصين الأنظمة](Blue-Team/translations/Hardening.ar.md)
- [📝 مرجع قواعد Sigma](Blue-Team/translations/Sigma-Rules.ar.md)
- [🔬 مرجع قواعد YARA](Blue-Team/translations/YARA-Rules.ar.md)
- [🛡️ مراجع الفريق الأزرق (Blue Team)](Blue-Team/translations/README.ar.md)

<a id="category-03"></a>
## أمن الحوسبة السحابية

- [🟠 ورقة مرجعية لاختبار اختراق AWS](Cloud-Security/translations/AWS-Pentesting.ar.md)
- [🔵 ورقة مرجعية لاختبار اختراق Azure](Cloud-Security/translations/Azure-Pentesting.ar.md)
- [🔴 ورقة مرجعية لاختبار اختراق GCP](Cloud-Security/translations/GCP-Pentesting.ar.md)
- [☁️ أوراق مرجعية لأمن السحابة](Cloud-Security/translations/README.ar.md)

<a id="category-04"></a>
## أمن تطبيقات الهواتف المحمولة

- [🤖 دليل مرجعي لاختبار اختراق Android](Mobile-Security/translations/Android-Pentesting.ar.md)
- [🍎 دليل مرجعي لاختبار اختراق iOS](Mobile-Security/translations/iOS-Pentesting.ar.md)
- [📱 أدلة مرجعية لأمن الأجهزة المحمولة](Mobile-Security/translations/README.ar.md)

<a id="category-05"></a>
## أمن الحاويات

- [🐳 مرجع اختبار اختراق Docker](Container-Security/translations/Docker-Pentesting.ar.md)
- [☸️ مرجع اختبار اختراق Kubernetes](Container-Security/translations/Kubernetes-Pentesting.ar.md)
- [🐳 مراجع أمن الحاويات](Container-Security/translations/README.ar.md)

<a id="category-06"></a>
## الهندسة الاجتماعية

- [🎣 ورقة مرجعية للتصيد الاحتيالي (Phishing)](Social-Engineering/translations/Phishing.ar.md)
- [🎭 ورقة مرجعية لاختلاق الذرائع (Pretexting)](Social-Engineering/translations/Pretexting.ar.md)
- [🎭 أوراق مرجعية للهندسة الاجتماعية (Social Engineering)](Social-Engineering/translations/README.ar.md)

<a id="category-07"></a>
## قوالب التقارير

- [📝 قالب تقرير اختبار الاختراق](Reporting/translations/Pentest-Report-Template.ar.md)
- [🐛 قالب تقرير مكافآت اكتشاف الثغرات (Bug Bounty)](Reporting/translations/Bug-Bounty-Report-Template.ar.md)
- [📊 قالب الملخص التنفيذي](Reporting/translations/Executive-Summary-Template.ar.md)

<a id="category-08"></a>
## استخبارات المصادر المفتوحة (OSINT)

- [👤 استخبارات المصادر المفتوحة للبحث عن الأشخاص](OSINT/translations/People-Search.ar.md)
- [📧 مرجع استخبارات المصادر المفتوحة للبريد الإلكتروني](OSINT/translations/Email-OSINT.ar.md)
- [📱 استخبارات المصادر المفتوحة لمنصات التواصل](OSINT/translations/Social-Media-OSINT.ar.md)
- [🌐 استخبارات المصادر المفتوحة للنطاقات وعناوين IP](OSINT/translations/Domain-IP-OSINT.ar.md)
- [🖼️ استخبارات المصادر المفتوحة للصور](OSINT/translations/Image-OSINT.ar.md)
- [🔍 مرجع استخبارات المصادر المفتوحة (OSINT)](OSINT/translations/README.ar.md)

<a id="category-09"></a>
## اختبار اختراق الشبكات

- [🔍 ورقة مرجعية لفحص المنافذ (Port Scanning)](Network-Pentesting/translations/Port-Scanning.ar.md)
- [📂 ورقة مرجعية لاستكشاف الشبكات (Network Enumeration)](Network-Pentesting/translations/Network-Enumeration.ar.md)
- [🕵️ هجمات الوسيط (Man-in-the-Middle أو MITM)](Network-Pentesting/translations/MITM-Attacks.ar.md)
- [💥 ورقة مرجعية لاستغلال الخدمات (Service Exploitation)](Network-Pentesting/translations/Service-Exploitation.ar.md)
- [🌐 ورقة مرجعية لاختبار اختراق الشبكات](Network-Pentesting/translations/README.ar.md)

<a id="category-10"></a>
## أدلة مسابقات CTF

- [🌐 مرجع تحديات الويب في CTF](CTF/translations/Web-CTF.ar.md)
- [🔐 مرجع تحديات التشفير في CTF](CTF/translations/Crypto-CTF.ar.md)
- [🔄 مرجع تحديات الهندسة العكسية في CTF](CTF/translations/Reverse-Engineering-CTF.ar.md)
- [🔬 مرجع تحديات الأدلة الجنائية الرقمية في CTF](CTF/translations/Forensics-CTF.ar.md)
- [💥 مرجع تحديات استغلال الملفات التنفيذية (Pwn) في CTF](CTF/translations/Pwn-CTF.ar.md)
- [🏁 مراجع مسابقات التقاط العلم (CTF)](CTF/translations/README.ar.md)

<a id="category-11"></a>
## أمن إنترنت الأشياء

- [💾 ورقة مرجعية لتحليل البرامج الثابتة (Firmware)](IoT-Hacking/translations/Firmware-Analysis.ar.md)
- [🔧 ورقة مرجعية لاختبار اختراق العتاد (Hardware Hacking)](IoT-Hacking/translations/Hardware-Hacking.ar.md)
- [📡 ورقة مرجعية لاختبار اختراق إنترنت الأشياء (IoT)](IoT-Hacking/translations/README.ar.md)

<a id="category-12"></a>
## أطر استغلال الثغرات

- [🔴 Metasploit Framework — دليل مرجعي شامل](Metasploit/translations/README.ar.md)
- [🎭 Meterpreter — دليل مرجعي شامل](Metasploit/translations/Meterpreter.ar.md)
- [🔑 Mimikatz — ورقة مرجعية شاملة](Mimikatz/translations/README.ar.md)
- [💻 PowerShell — دليل مرجعي شامل لاختبار الاختراق](PowerShell/translations/README.ar.md)
- [🐧 أوامر Linux وBash — مرجع شامل لاختبار الاختراق](Linux-Commands/translations/README.ar.md)

<a id="category-13"></a>
## الاستطلاع والفحص

- [🔍 Nmap — دليل مرجعي شامل](Nmap/translations/README.ar.md)
- [🚀 Gobuster — المرجع الشامل](Gobuster/translations/README.ar.md)
- [🕷️ Nikto — ورقة مرجعية شاملة](Nikto/translations/README.ar.md)

<a id="category-14"></a>
## اختبار تطبيقات الويب

- [💉 SQLMap — دليل مرجعي شامل](SQLMap/translations/README.ar.md)
- [🔶 Burp Suite — المرجع الشامل](Burp-Suite/translations/README.ar.md)
- [⚡ OWASP ZAP — ورقة مرجعية شاملة](OWASP-ZAP/translations/README.ar.md)

<a id="category-15"></a>
## فحص كلمات المرور واستعادتها

- [🔓 Hydra — ورقة مرجعية شاملة](Hydra/translations/README.ar.md)
- [🔨 John the Ripper — المرجع الشامل](John-The-Ripper/translations/README.ar.md)
- [⚡ Hashcat — دليل مرجعي شامل](Hashcat/translations/README.ar.md)

<a id="category-16"></a>
## تحليل الشبكات

- [🦈 Wireshark — المرجع الشامل](Wireshark/translations/README.ar.md)
- [📡 tcpdump — ورقة مرجعية شاملة](tcpdump/translations/README.ar.md)

<a id="category-17"></a>
## مكافآت اكتشاف الثغرات

- [🐛 منهجية البحث عن الثغرات ضمن برامج المكافآت (Bug Bounty)](Bug-Bounty-Methodology/translations/README.ar.md)
- [🎯 Nuclei — دليل مرجعي شامل](Nuclei/translations/README.ar.md)
- [🚀 ffuf — المرجع الشامل](ffuf/translations/README.ar.md)
- [🔍 Subfinder — ورقة مرجعية شاملة](Subfinder/translations/README.ar.md)
- [🌐 httpx — دليل مرجعي شامل](httpx/translations/README.ar.md)
- [🌐 Amass — رسم خريطة سطح الهجوم](Amass/translations/README.ar.md)
- [🔗 GAU — جمع عناوين URL المعروفة (Get All URLs)](GAU/translations/README.ar.md)
- [⚔️ Katana — زاحف ويب من الجيل الجديد](Katana/translations/README.ar.md)
- [🔍 Arjun — اكتشاف معاملات HTTP المخفية](Arjun/translations/README.ar.md)
- [🦊 Dalfox — إطار عمل لفحص ثغرات XSS](Dalfox/translations/README.ar.md)

<a id="category-18"></a>
## مجموعة الحمولات (Payloads)

- [💉 مجموعة حمولات البرمجة النصية عبر المواقع (XSS)](Payloads/translations/XSS.ar.md)
- [💉 حمولات حقن SQL](Payloads/translations/SQLi.ar.md)
- [📂 مجموعة حمولات تضمين الملفات المحلية (LFI)](Payloads/translations/LFI.ar.md)
- [🔥 مجموعة حمولات حقن قوالب الخادم (SSTI)](Payloads/translations/SSTI.ar.md)
- [💻 حمولات حقن الأوامر (Command Injection)](Payloads/translations/Command-Injection.ar.md)
- [🍃 حمولات حقن NoSQL](Payloads/translations/NoSQL-Injection.ar.md)
- [🔓 حمولات إلغاء التسلسل (Deserialization)](Payloads/translations/Deserialization.ar.md)
- [🔌 مرجع سريع لهجمات WebSocket](Payloads/translations/WebSocket-Attacks.ar.md)
- [📊 مرجع سريع لحقن GraphQL](Payloads/translations/GraphQL-Injection.ar.md)

<a id="category-19"></a>
## ثغرات الويب

- [🔌 مرجع اختبار أمن واجهات API](API-Security/translations/README.ar.md)
- [🔓 IDOR — مرجع مباشر غير آمن إلى كائن](IDOR/translations/README.ar.md)
- [🌐 SSRF - تزوير الطلبات من جانب الخادم](SSRF/translations/README.ar.md)
- [📄 XXE — حقن الكيانات الخارجية في XML](XXE/translations/README.ar.md)
- [⚡ مرجع حالات التسابق (Race Conditions)](Race-Conditions/translations/README.ar.md)
- [🔐 مرجع سريع لتجاوز المصادقة](Auth-Bypass/translations/README.ar.md)
- [🌍 ورقة مرجعية لأخطاء إعداد CORS](CORS/translations/README.ar.md)
- [🔀 مرجع إعادة التوجيه المفتوحة (Open Redirect)](Open-Redirect/translations/README.ar.md)

<a id="category-20"></a>
## تقنيات الهجوم المتقدمة

- [🛡️ مرجع سريع لتجاوز جدران حماية تطبيقات الويب (WAF)](WAF-Bypass/translations/README.ar.md)
- [☁️ ورقة مرجعية لتجاوز Cloudflare](Cloudflare-Bypass/translations/README.ar.md)
- [🎯 ورقة مرجعية للاستحواذ على النطاقات الفرعية (Subdomain Takeover)](Subdomain-Takeover/translations/README.ar.md)
- [💾 ورقة مرجعية لتسميم ذاكرة الويب المؤقتة](Cache-Poisoning/translations/README.ar.md)
- [📦 مرجع سريع لتهريب طلبات HTTP](HTTP-Request-Smuggling/translations/README.ar.md)
- [🧬 ورقة مرجعية لتلوث النماذج الأولية (Prototype Pollution)](Prototype-Pollution/translations/README.ar.md)

<a id="category-21"></a>
## البحث المتقدم وOSINT

- [🔍 البحث المتقدم في Google ‏(Google Dorking) - مرجع شامل](Google-Dorking/translations/README.ar.md)
- [🌐 Shodan — ورقة مرجعية شاملة](Shodan/translations/README.ar.md)
- [🐙 ورقة مرجعية شاملة للبحث المتقدم في GitHub](GitHub-Dorking/translations/README.ar.md)

<a id="category-22"></a>
## تصعيد الصلاحيات

- [🐧 تصعيد الصلاحيات في Linux - مرجع شامل](Linux-PrivEsc/translations/README.ar.md)
- [🪟 ورقة مرجعية شاملة لرفع الصلاحيات في Windows](Windows-PrivEsc/translations/README.ar.md)

<a id="category-23"></a>
## الأدلة الجنائية الرقمية

- [🧠 Volatility — ورقة مرجعية للتحليل الجنائي للذاكرة](Volatility/translations/README.ar.md)
- [🔍 ورقة مرجعية لمنصة الأدلة الجنائية الرقمية Autopsy](Autopsy/translations/README.ar.md)
- [📷 ExifTool - مرجع سريع لاستخراج البيانات الوصفية](ExifTool/translations/README.ar.md)
- [🔧 Binwalk - ورقة مرجعية لتحليل البرامج الثابتة](Binwalk/translations/README.ar.md)

<a id="category-24"></a>
## الهندسة العكسية

- [🔍 ورقة مرجعية للهندسة العكسية باستخدام Ghidra](Ghidra/translations/README.ar.md)
- [🐛 GDB - مرجع سريع لمصحّح GNU](GDB/translations/README.ar.md)
- [🔧 x64dbg - ورقة مرجعية لتنقيح برامج Windows](x64dbg/translations/README.ar.md)

<a id="category-25"></a>
## أمن شبكات WiFi

- [📶 Aircrack-ng - مرجع سريع لحزمة اختبار أمن WiFi](Aircrack-ng/translations/README.ar.md)
- [📶 ورقة مرجعية لأداة تدقيق WiFi المؤتمتة Wifite](Wifite/translations/README.ar.md)
- [🦈 Bettercap - ورقة مرجعية لإطار هجمات الشبكات](Bettercap/translations/README.ar.md)

<a id="category-26"></a>
## Active Directory

- [🏢 منهجية اختبار الهجمات على Active Directory](AD-Attack-Methodology/translations/README.ar.md)
- [🩸 BloodHound — تصوير مسارات الهجوم في Active Directory](BloodHound/translations/README.ar.md)
- [🐍 Impacket - مجموعة أدوات Python لهجمات Active Directory](Impacket/translations/README.ar.md)
- [🗡️ CrackMapExec - أداة متعددة الاستخدامات لاختبار AD](CrackMapExec/translations/README.ar.md)
- [🎫 Rubeus — مجموعة أدوات استغلال Kerberos](Rubeus/translations/README.ar.md)
- [⚡ PowerView - تعداد Active Directory باستخدام PowerShell](PowerView/translations/README.ar.md)
- [🎣 Responder - تسميم استجابات LLMNR/NBT-NS](Responder/translations/README.ar.md)
- [😈 Evil-WinRM — صدفة Windows عن بُعد](Evil-WinRM/translations/README.ar.md)
- [🔑 Kerbrute - تعداد مستخدمي Kerberos](Kerbrute/translations/README.ar.md)

<a id="category-27"></a>
## الموارد

- [📚 قوائم الكلمات (Wordlists) - دليل مرجعي شامل](Wordlists/translations/README.ar.md)
- [🐉 أدوات Kali Linux — مرجع شامل (600+ أداة)](Kali-Linux-Tools/translations/README.ar.md)

## كيفية استخدام الأدلة

اختر قسمًا ثم افتح الدليل المطلوب. عدّل الأمثلة لتناسب مختبرك، فقد تختلف الإصدارات والمتطلبات والصلاحيات. تبقى أسماء الأدوات والخيارات والمسارات والمصطلحات التقنية الضرورية بصيغتها الأصلية. للاطلاع دون اتصال، نزّل المستودع أو استنسخه.

```bash
git clone https://github.com/Ilias1988/Hacking-Cheatsheets.git
cd Hacking-Cheatsheets
```

## المساهمة

أبلغ عن أخطاء الترجمة عبر Issues واقترح التصحيحات من خلال pull request. اقرأ أولًا [إرشادات المساهمة باللغة الإنجليزية](CONTRIBUTING.md).

## الاستخدام المصرّح به

هذه المواد مخصّصة للتعلّم واختبارات الأمن المصرّح بها. استخدم الأمثلة على أنظمتك الخاصة أو بموافقة صريحة فقط.

## الترخيص

يتاح المشروع بموجب [ترخيص MIT](LICENSE).

## دعم المشروع

إذا أفادتك الأدلة، أضف نجمة إلى المستودع وشاركه وأبلغ عن الأخطاء.
