# ISRAA — Information Security, Risk & Audit | Algeria

**[English](#english) · [Français](#français) · [العربية](#العربية)**

Latest Release: **1.3.3** (early) · [All Releases](https://github.com/0uss4m4/israa-releases/releases)

<p align="center">
  <img src="docs/rnsi-matrix-fr.png" alt="RNSI compliance matrix (French)" width="640">
  &nbsp;
  <img src="docs/checklists-phone-ar.png" alt="Checklist runs on a phone (Arabic)" width="200">
</p>

---

## English

ISRAA is an on-premise platform for IT and security teams in Algeria. It ships with the national information
security reference (**RNSI**) and **Law 18-07** on personal data protection, ready to use. It runs on your own
server, in Arabic, French and English, and never needs the internet.

### What's new in 1.3

- **Assets:** relationships, racks, ports and cables traced through patch panels; a printed rack map with a QR code;
  ports proposed by connectors and accepted in bulk.
- **Cables found for you (1.3.3):** cable suggestions read from switch LLDP and MAC tables and the firewall ARP
  table, through patch panels; unknown devices listed for review; every asset has an owner, a criticality and its
  UPS or PDU.
- **Access grants:** who has access to which application, backed by a signed form; a daily check lists access
  with no signed form.
- **Software licences:** a register with renewal reminders, evidence and CSV import.
- **ISRAA licence:** without a valid licence ISRAA becomes read-only (see [Licence](#licence)).

### Features

**Available now**

- RNSI 2020 (510 requirements, 22 domains), Law 18-07 and Decree 20-05, with a Statement of applicability
- RNSI matrix per site and period, exported to PDF and Excel
- Daily checklists on a phone, with photos and proof
- Corrective actions closed only with proof and another person's sign-off
- Evidence vault (SHA-256) and an audit log nobody can quietly edit
- Framework audits with a compliance score
- Asset register filled by connectors, with racks, ports and cables
- Access grants and software licences registers
- Register of processing activities synced from the ANPDP portal connector (credentials never stored)
- Local or directory sign-in, roles, authenticator app
- Signed offline updates with backup and automatic rollback; nightly backups

**Coming next:** automated checks · risk register (ISO/IEC 27005) · Law 18-07 depth (DPIA, data subject requests,
breaches) · business continuity · supplier assessments.

**Pre-beta:** expect rough edges. This repository holds the installable Releases only.

### Connectors

Connectors read from the tools you already run, through their APIs: no network scanning. What they read is
proposed, and a person accepts it.

| Connector | What it brings into ISRAA |
|---|---|
| Wazuh | PCs and servers, their software and network interfaces |
| Zabbix | Network devices, ports, cables (LLDP, MAC and ARP tables), firewall health |
| Active Directory | Sign-in, users, directory and mailbox access |
| ANPDP portal | Your Law 18-07 declarations, into the register of processing activities |

More connectors are coming.

### Install (about 15 minutes)

You need a fresh **Ubuntu Server 24.04** virtual machine: 4 vCPU, 8 GB RAM, 100 GB disk, a fixed IP address.
Replace `X.Y.Z` with the newest version from the [Releases page](https://github.com/0uss4m4/israa-releases/releases).

```sh
mkdir -p ~/israa && cd ~/israa
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/israa-X.Y.Z.tar
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/install.sh
chmod +x install.sh
sudo ./install.sh
```

1. Check the **root key fingerprint** it prints: `5c29:5c23:77e1:55d1:5dfd:6623:8ca5:6365`. If it differs, stop
   (Ctrl-C).
2. Answer three questions: a DNS name, an IP address for phones, a backup folder.
3. Open the address it prints, enter the one-time **setup token** and create the first Admin.

No internet at the site? Copy both files in by USB and run the same commands from `chmod`.

### Update

```sh
sudo israa update --latest
```

ISRAA takes a backup first and rolls back by itself if the update fails. `sudo israa status` shows the version and
this server's **Appliance id**.

### Licence

Updates need an ISRAA licence. Without a valid one, ISRAA becomes **read-only** 30 days after first use (or 30 days
after maintenance ends). Reading, evidence download and backups keep working. To get a licence, send your Appliance id
to the address below.

### Feedback

Every remark helps: what was unclear, what broke, what you would need. Write to **doctorhou0[@]gmail.com**.

---

## Français

ISRAA est une plateforme installée chez vous pour les équipes informatique et sécurité en Algérie. Elle est livrée
avec le référentiel national de sécurité de l'information (**RNSI**) et la **loi 18-07** sur la protection des
données à caractère personnel, prêts à l'emploi. Elle fonctionne sur votre propre serveur, en arabe, français et
anglais, sans jamais avoir besoin d'Internet.

### Nouveautés de la 1.3

- **Actifs :** relations, baies, ports et câbles suivis à travers les panneaux de brassage ; plan de baie imprimé
  avec QR code ; ports proposés par les connecteurs et acceptés en masse.
- **Câbles trouvés pour vous (1.3.3) :** suggestions de câbles lues dans les tables LLDP et MAC des commutateurs
  et la table ARP du pare-feu, à travers les panneaux de brassage ; appareils inconnus listés pour revue ; chaque
  actif a un responsable, une criticité et son onduleur ou PDU.
- **Droits d'accès :** qui a accès à quelle application, justifié par un formulaire signé ; un contrôle quotidien
  liste les accès sans formulaire signé.
- **Licences logicielles :** un registre avec rappels de renouvellement, preuves et import CSV.
- **Licence ISRAA :** sans licence valide, ISRAA passe en lecture seule (voir [Licence](#licence-1)).

### Fonctionnalités

**Disponible**

- RNSI 2020 (510 exigences, 22 domaines), loi 18-07 et décret 20-05, avec déclaration d'applicabilité
- Matrice RNSI par site et période, export PDF et Excel
- Checklists quotidiennes sur téléphone, avec photos et preuves
- Actions correctives clôturées uniquement avec preuve et validation par une autre personne
- Coffre de preuves (SHA-256) et journal d'audit infalsifiable
- Audits par référentiel avec score de conformité
- Inventaire des actifs alimenté par les connecteurs, avec baies, ports et câbles
- Registres des droits d'accès et des licences logicielles
- Registre des traitements synchronisé par le connecteur du portail de l'ANPDP (identifiants jamais conservés)
- Connexion locale ou par annuaire, rôles, application d'authentification
- Mises à jour signées hors ligne avec sauvegarde et retour arrière automatique ; sauvegardes nocturnes

**Bientôt :** contrôles automatiques · registre des risques (ISO/IEC 27005) · loi 18-07 approfondie (AIPD, demandes
des personnes, violations) · continuité d'activité · évaluation des fournisseurs.

**Pré-bêta :** quelques imperfections sont possibles. Ce dépôt contient uniquement les versions installables.

### Connecteurs

Les connecteurs lisent les outils que vous utilisez déjà, par leurs API : aucun scan du réseau. Ce qu'ils lisent
est proposé, et une personne l'accepte.

| Connecteur | Ce qu'il apporte à ISRAA |
|---|---|
| Wazuh | PC et serveurs, leurs logiciels et interfaces réseau |
| Zabbix | Équipements réseau, ports, câbles (tables LLDP, MAC et ARP), état du pare-feu |
| Active Directory | Connexion, utilisateurs, accès à l'annuaire et aux boîtes mail |
| Portail de l'ANPDP | Vos déclarations loi 18-07, dans le registre des traitements |

D'autres connecteurs arrivent.

### Installer (environ 15 minutes)

Il vous faut une machine virtuelle **Ubuntu Server 24.04** neuve : 4 vCPU, 8 Go de RAM, 100 Go de disque, une
adresse IP fixe. Remplacez `X.Y.Z` par la version la plus récente de la
[page des versions](https://github.com/0uss4m4/israa-releases/releases).

```sh
mkdir -p ~/israa && cd ~/israa
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/israa-X.Y.Z.tar
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/install.sh
chmod +x install.sh
sudo ./install.sh
```

1. Vérifiez l'**empreinte de la clé racine** affichée : `5c29:5c23:77e1:55d1:5dfd:6623:8ca5:6365`. Si elle
   diffère, arrêtez (Ctrl-C).
2. Répondez à trois questions : un nom DNS, une adresse IP pour les téléphones, un dossier de sauvegarde.
3. Ouvrez l'adresse affichée, saisissez le **jeton d'installation** à usage unique et créez le premier Admin.

Pas d'Internet sur le site ? Copiez les deux fichiers par clé USB et lancez les mêmes commandes à partir de `chmod`.

### Mettre à jour

```sh
sudo israa update --latest
```

ISRAA fait d'abord une sauvegarde et revient seul en arrière si la mise à jour échoue. `sudo israa status` affiche
la version et l'**identifiant d'appliance** de ce serveur.

### Licence

Les mises à jour nécessitent une licence ISRAA. Sans licence valide, ISRAA passe en **lecture seule** 30 jours
après la première utilisation (ou 30 jours après la fin de la maintenance). La consultation, le téléchargement des
preuves et les sauvegardes continuent de fonctionner. Pour obtenir une licence, envoyez votre identifiant
d'appliance à l'adresse ci-dessous.

### Vos retours

Chaque remarque compte : ce qui n'était pas clair, ce qui a cassé, ce dont vous auriez besoin. Écrivez à
**doctorhou0[@]gmail.com**.

---

## العربية

<div dir="rtl">

إسراء منصة تُثبَّت على خوادمكم، موجّهة لفرق المعلوماتية والأمن في الجزائر. تأتي جاهزة مع المرجع الوطني لأمن
المعلومات (**RNSI**) و**القانون 18-07** المتعلق بحماية المعطيات ذات الطابع الشخصي. تعمل على خادمكم الخاص، بالعربية
والفرنسية والإنجليزية، ودون الحاجة إلى الإنترنت.

### الجديد في الإصدار 1.3

- **الأصول:** العلاقات والخزائن والمنافذ والكوابل متتبَّعة عبر لوحات التوصيل؛ مخطط خزانة مطبوع برمز QR؛ منافذ
  تقترحها الموصّلات وتُقبل دفعة واحدة.
- **الكوابل تُكتشف لكم (1.3.3):** اقتراحات كوابل مقروءة من جداول LLDP وMAC في المبدّلات وجدول ARP في الجدار
  الناري، عبر لوحات التوصيل؛ الأجهزة المجهولة معروضة للمراجعة؛ لكل أصل مسؤول ودرجة أهمية ومصدر طاقته (UPS أو PDU).
- **صلاحيات الوصول:** من يملك الوصول إلى أي تطبيق، مدعومًا باستمارة موقّعة؛ فحص يومي يُظهر الوصول دون استمارة موقّعة.
- **تراخيص البرمجيات:** سجل مع تذكيرات التجديد والأدلة والاستيراد من CSV.
- **ترخيص إسراء:** دون ترخيص صالح تصبح إسراء للقراءة فقط (انظر الترخيص أدناه).

### الميزات

**متوفر الآن**

- المرجع RNSI 2020 (510 متطلبات، 22 مجالًا) والقانون 18-07 والمرسوم 20-05، مع بيان قابلية التطبيق
- مصفوفة RNSI حسب الموقع والفترة، مع التصدير إلى PDF وExcel
- قوائم تحقق يومية على الهاتف، بالصور والأدلة
- إجراءات تصحيحية لا تُغلق إلا بدليل ومصادقة شخص آخر
- خزنة أدلة (SHA-256) وسجل تدقيق لا يمكن تعديله خفية
- تدقيقات حسب الإطار مع درجة امتثال
- سجل الأصول تملؤه الموصّلات، مع الخزائن والمنافذ والكوابل
- سجلا صلاحيات الوصول وتراخيص البرمجيات
- سجل المعالجات مُزامَن عبر موصّل بوابة السلطة الوطنية ANPDP (بيانات الدخول لا تُحفظ أبدًا)
- دخول محلي أو عبر الدليل، أدوار، تطبيق مصادقة
- تحديثات موقّعة دون إنترنت مع نسخ احتياطي وتراجع تلقائي؛ نسخ احتياطي ليلي

**قريبًا:** فحوص تلقائية · سجل المخاطر (ISO/IEC 27005) · تعميق القانون 18-07 (تقييم الأثر، طلبات الأشخاص،
الانتهاكات) · استمرارية النشاط · تقييم الموردين.

**ما قبل النسخة التجريبية:** قد تصادفون بعض النقائص. يحتوي هذا المستودع على الإصدارات القابلة للتثبيت فقط.

### الموصّلات

تقرأ الموصّلات من الأدوات التي تستعملونها أصلًا، عبر واجهاتها البرمجية: دون أي مسح للشبكة. ما تقرؤه يُقترح، ويقبله
شخص.

| الموصّل | ما يجلبه إلى إسراء |
|---|---|
| Wazuh | الحواسيب والخوادم، برمجياتها وواجهاتها الشبكية |
| Zabbix | أجهزة الشبكة والمنافذ والكوابل (جداول LLDP وMAC وARP)، وحالة الجدار الناري |
| Active Directory | تسجيل الدخول، المستخدمون، الوصول إلى الدليل وصناديق البريد |
| بوابة السلطة الوطنية ANPDP | تصريحاتكم وفق القانون 18-07، في سجل المعالجات |

موصّلات أخرى قادمة.

### التثبيت (حوالي 15 دقيقة)

تحتاجون إلى آلة افتراضية جديدة بنظام **Ubuntu Server 24.04**: 4 معالجات افتراضية، 8 جيغابايت ذاكرة، 100 جيغابايت
قرص، وعنوان IP ثابت. استبدلوا `X.Y.Z` بأحدث إصدار من
[صفحة الإصدارات](https://github.com/0uss4m4/israa-releases/releases).

</div>

```sh
mkdir -p ~/israa && cd ~/israa
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/israa-X.Y.Z.tar
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/install.sh
chmod +x install.sh
sudo ./install.sh
```

<div dir="rtl">

1. تحقّقوا من **بصمة المفتاح الجذري** المعروضة: `5c29:5c23:77e1:55d1:5dfd:6623:8ca5:6365`. إن اختلفت، توقّفوا
   (Ctrl-C).
2. أجيبوا عن ثلاثة أسئلة: اسم DNS، عنوان IP للهواتف، مجلد النسخ الاحتياطي.
3. افتحوا العنوان المعروض، وأدخلوا **رمز الإعداد** الصالح لمرة واحدة، وأنشئوا أول حساب مسؤول (Admin).

لا يوجد إنترنت في الموقع؟ انسخوا الملفين عبر USB ونفّذوا الأوامر نفسها بدءًا من `chmod`.

### التحديث

</div>

```sh
sudo israa update --latest
```

<div dir="rtl">

تأخذ إسراء نسخة احتياطية أولًا وتتراجع تلقائيًا إن فشل التحديث. يعرض الأمر `sudo israa status` الإصدار
و**معرّف الجهاز** (Appliance id) لهذا الخادم.

### الترخيص

تتطلب التحديثات ترخيص إسراء. دون ترخيص صالح، تصبح إسراء **للقراءة فقط** بعد 30 يومًا من أول استعمال (أو 30 يومًا
بعد انتهاء الصيانة). تبقى القراءة وتنزيل الأدلة والنسخ الاحتياطي تعمل. للحصول على ترخيص، أرسلوا معرّف الجهاز إلى
العنوان أدناه.

### ملاحظاتكم

كل ملاحظة تفيدنا: ما لم يكن واضحًا، ما تعطّل، ما تحتاجونه. راسلونا على **doctorhou0[@]gmail.com**.

</div>

---

## Screenshots · Captures · لقطات الشاشة

**RNSI 2020** — browsing the framework · parcourir le référentiel · تصفّح المرجع

<p align="center">
  <img src="docs/rnsi-2020-frameworks-ar.gif" alt="Browsing the RNSI 2020 framework in ISRAA (Arabic)" width="760">
</p>

<p align="center">
  <img src="docs/rnsi-2020-overview-ar.png" alt="RNSI 2020 overview, coverage and import verification report (Arabic)" width="560">
</p>

<p align="center">
  <img src="docs/rnsi-2020-requirements-ar.png" alt="RNSI 2020 requirements grouped by domain (Arabic)" width="420">
  &nbsp;
  <img src="docs/rnsi-2020-requirement-detail-ar.png" alt="Requirement detail with guidance and control mapping (Arabic)" width="420">
</p>

**ANPDP sync** — Law 18-07 register · registre 18-07 · سجل 18-07

<p align="center">
  <img src="docs/anpdp-sync-result-ar.png" alt="ANPDP sync result: 41 processing activities, 1 declaration in progress, 4 authorisations, 2 sub-processors; 0 new, 0 modified, 0 removed" width="520">
</p>

<p align="center">
  <img src="docs/anpdp-sync-register-ar.png" alt="Register of processing activities after a re-sync: 46 rows, 0 new, 0 modified, 0 removed" width="820">
</p>

*ANPDP registration numbers and processing names masked.*

---

© ISRAA. All rights reserved. Releases are provided free of charge for testing only, without warranty; they may not
be redistributed or resold.
