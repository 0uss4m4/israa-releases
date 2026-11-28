# ISRAA — Information Security, Risk & Audit | Algeria

**English** — ISRAA is an on-premise platform for IT and security teams in Algeria. It ships with the national
information security reference (**RNSI**) and **Law 18-07** on personal data protection, ready to use: daily
checklists answered from a phone, evidence that cannot be quietly changed, corrective actions with sign-off, audits
and compliance reports. It runs on your own server, in Arabic, French and English, and never needs the internet.

**Français** — ISRAA est une plateforme installée chez vous pour les équipes informatique et sécurité en Algérie.
Elle est livrée avec le référentiel national de sécurité de l'information (**RNSI**) et la **loi 18-07** relative à
la protection des données à caractère personnel, prêts à l'emploi : checklists quotidiennes depuis un téléphone,
preuves infalsifiables, actions correctives avec validation, audits et rapports de conformité. Elle fonctionne sur
votre propre serveur, en arabe, français et anglais, sans jamais avoir besoin d'Internet.

<div dir="rtl">

**العربية** — إسراء منصة تُثبَّت على خوادمكم، موجّهة لفرق المعلوماتية والأمن في الجزائر. تأتي جاهزة مع المرجع
الوطني لأمن المعلومات (**RNSI**) و**القانون 18-07** المتعلق بحماية المعطيات ذات الطابع الشخصي: قوائم تحقق يومية من
الهاتف، أدلة لا يمكن تعديلها خفية، إجراءات تصحيحية مع المصادقة، تدقيقات وتقارير امتثال. تعمل على خادمكم الخاص،
بالعربية والفرنسية والإنجليزية، ودون الحاجة إلى الإنترنت.

</div>

<p align="center">
  <img src="docs/rnsi-matrix-fr.png" alt="RNSI compliance matrix (French)" width="640">
  &nbsp;
  <img src="docs/checklists-phone-ar.png" alt="Checklist runs on a phone (Arabic)" width="200">
</p>

## Features

**Available now**

- **Frameworks ready to use:** RNSI 2020, Law 18-07 on personal data and Presidential Decree 20-05, in Arabic,
  French and English, with a Statement of applicability
- **Compliance by domain:** an RNSI matrix per site and period, showing what each result rests on, exported to PDF
  and Excel
- **Daily checklists on a phone:** recurring runs that open and close by themselves, answered with photos and proof
- **Corrective actions (CAPA):** a failed check becomes an action that closes only with proof and someone else's
  sign-off
- **Evidence vault:** every file fingerprinted (SHA-256) and re-checked on download; an audit log nobody can quietly
  edit
- **Audits:** run a framework audit, attach evidence to answers, get a compliance score
- **Asset register:** filled read-only from Wazuh and Zabbix, every new asset approved by a person
- **Personal data:** the register of processing activities synced from the ANPDP portal
- **Accounts:** local or Active Directory sign-in, roles, authenticator app (TOTP)
- **Operations:** signed offline updates from a web page, with a backup first and automatic rollback; nightly backups

**Coming next**

- Asset page with live state from Zabbix and Wazuh (disk, problems, vulnerabilities)
- Automated checks from connectors: a failed backup becomes a failed check by itself
- Risk register aligned with ISO/IEC 27005, policies and committee minutes
- Law 18-07 depth: data protection impact assessments, data subject requests, breach register, ANPDP filings
- Business continuity: BIA, continuity and recovery plans, recovery tests
- Supplier and third-party assessments

**Pre-beta:** expect rough edges. This repository holds the installable Releases only.

## What you need

- A fresh **Ubuntu Server 24.04** virtual machine: 4 vCPU, 8 GB RAM, 100 GB disk, a fixed IP address
- About 15 minutes

## Install

Take the newest Release from the [Releases page](https://github.com/0uss4m4/israa-releases/releases) and replace
`X.Y.Z` with its version:

```sh
mkdir -p ~/israa && cd ~/israa
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/israa-X.Y.Z.tar
curl -fLO https://github.com/0uss4m4/israa-releases/releases/download/vX.Y.Z/install.sh
chmod +x install.sh
sudo ./install.sh
```

1. The installer checks the Release's signature and prints the **ISRAA root key fingerprint**. It must be
   `5c29:5c23:77e1:55d1:5dfd:6623:8ca5:6365`. If it differs, stop (Ctrl-C).
2. It asks for a DNS name, an IP address for phones and a backup folder, then asks you to confirm.
3. It sets everything up and prints the address and a one-time **setup token**.
4. Open the address in a browser, enter the token and create the first Admin account.

No internet at the site? Copy both files in by USB and run the same command.

## Update

```sh
sudo israa update --latest
```

ISRAA takes a backup first and rolls back by itself if the update fails. `sudo israa status` shows the version and
this server's **Appliance id**.

ISRAA keeps working without a licence; a licence is only needed to receive updates. To get one, send your
Appliance id to the address below.

## Feedback

Testing ISRAA? Every remark helps: what was unclear, what broke, what you would need.
Write to **doctorhou0@gmail.com**.

---

© ISRAA. All rights reserved. Releases are provided free of charge for testing only, without warranty; they may not
be redistributed or resold.
