# 🔴 Hacking Cheatsheets — Version française

[🇬🇧 English](README.md) • [🇬🇷 Ελληνικά](README.el.md) • [🇹🇷 Türkçe](README.tr.md) • [🇮🇹 Italiano](README.it.md) • [🇩🇪 Deutsch](README.de.md) • [🇷🇺 Русский](README.ru.md) • [🇫🇷 Français](README.fr.md) • [🇪🇸 Español](README.es.md) • [🇵🇹 Português (Portugal)](README.pt.md) • [🌐 العربية](README.ar.md) • [🇨🇳 简体中文](README.zh-CN.md) • [🇳🇴 Norsk (Bokmål)](README.nb.md)

Des guides pratiques pour les tests d’intrusion, la sécurité défensive, les exercices CTF et les outils de cybersécurité. Cette page donne accès aux 127 documents des 77 dossiers thématiques, traduits de l’anglais.

## 📚 Glossaire de cybersécurité de DaySec

Le [glossaire de cybersécurité de DaySec](https://daysec.org/glossary/) accompagne la lecture des aide-mémoires et des avis de sécurité. Il rassemble 172 termes en anglais, dont CVE, CVSS, CSP et JWT. Vous pouvez rechercher un sigle ou un nom complet, filtrer par thème ou parcourir l’index de A à Z.

## 📋 Sommaire des catégories

- [Méthodologie d’attaque (Kill Chain)](#category-01)
- [Blue Team et sécurité défensive](#category-02)
- [Sécurité du cloud](#category-03)
- [Sécurité des applications mobiles](#category-04)
- [Sécurité des conteneurs](#category-05)
- [Ingénierie sociale](#category-06)
- [Modèles de rapports](#category-07)
- [OSINT et sources ouvertes](#category-08)
- [Tests d’intrusion réseau](#category-09)
- [Guides CTF](#category-10)
- [Sécurité de l’IoT](#category-11)
- [Frameworks d’exploitation](#category-12)
- [Reconnaissance et analyse](#category-13)
- [Tests des applications web](#category-14)
- [Vérification et récupération des mots de passe](#category-15)
- [Analyse réseau](#category-16)
- [Bug bounty](#category-17)
- [Collection de charges utiles](#category-18)
- [Vulnérabilités web](#category-19)
- [Techniques d’attaque avancées](#category-20)
- [Dorking et OSINT](#category-21)
- [Élévation de privilèges](#category-22)
- [Investigation numérique](#category-23)
- [Rétro-ingénierie](#category-24)
- [Sécurité WiFi](#category-25)
- [Active Directory](#category-26)
- [Ressources](#category-27)

<a id="category-01"></a>
## Méthodologie d’attaque (Kill Chain)

- [🚪 Phase 1: Accès initial](Attack-Methodology/translations/01-Initial-Access.fr.md)
- [🔍 Phase 2: Découverte / énumération](Attack-Methodology/translations/02-Enumeration.fr.md)
- [⬆️ Phase 3: Élévation de privilèges](Attack-Methodology/translations/03-Privilege-Escalation.fr.md)
- [➡️ Phase 4: Déplacement latéral](Attack-Methodology/translations/04-Lateral-Movement.fr.md)
- [🔒 Phase 5: Persistance](Attack-Methodology/translations/05-Persistence.fr.md)
- [🛡️ Phase 6: Évasion des défenses](Attack-Methodology/translations/06-Defense-Evasion.fr.md)
- [🎯 Phase 7: Actions sur les objectifs](Attack-Methodology/translations/07-Actions-Objectives.fr.md)
- [🎯 Méthodologie d’attaque — Kill Chain](Attack-Methodology/translations/README.fr.md)

<a id="category-02"></a>
## Blue Team et sécurité défensive

- [🚨 Aide-mémoire : réponse aux incidents](Blue-Team/translations/Incident-Response.fr.md)
- [📊 Aide-mémoire : analyse des journaux](Blue-Team/translations/Log-Analysis.fr.md)
- [📈 Aide-mémoire : détection avec un SIEM](Blue-Team/translations/SIEM-Detection.fr.md)
- [🎯 Aide-mémoire : recherche proactive de menaces](Blue-Team/translations/Threat-Hunting.fr.md)
- [🔒 Aide-mémoire : durcissement des systèmes](Blue-Team/translations/Hardening.fr.md)
- [📝 Aide-mémoire : règles Sigma](Blue-Team/translations/Sigma-Rules.fr.md)
- [🔬 Aide-mémoire : règles YARA](Blue-Team/translations/YARA-Rules.fr.md)
- [🛡️ Aide-mémoire de la Blue Team](Blue-Team/translations/README.fr.md)

<a id="category-03"></a>
## Sécurité du cloud

- [🟠 Fiche pratique de test d’intrusion AWS](Cloud-Security/translations/AWS-Pentesting.fr.md)
- [🔵 Fiche pratique de test d’intrusion Azure](Cloud-Security/translations/Azure-Pentesting.fr.md)
- [🔴 Fiche pratique de test d’intrusion GCP](Cloud-Security/translations/GCP-Pentesting.fr.md)
- [☁️ Fiches pratiques de sécurité cloud](Cloud-Security/translations/README.fr.md)

<a id="category-04"></a>
## Sécurité des applications mobiles

- [🤖 Fiche pratique de test d’intrusion Android](Mobile-Security/translations/Android-Pentesting.fr.md)
- [🍎 Fiche pratique de test d’intrusion iOS](Mobile-Security/translations/iOS-Pentesting.fr.md)
- [📱 Fiches pratiques de sécurité mobile](Mobile-Security/translations/README.fr.md)

<a id="category-05"></a>
## Sécurité des conteneurs

- [🐳 Fiche pratique de test d’intrusion Docker](Container-Security/translations/Docker-Pentesting.fr.md)
- [☸️ Fiche pratique de test d’intrusion Kubernetes](Container-Security/translations/Kubernetes-Pentesting.fr.md)
- [🐳 Fiches pratiques de sécurité des conteneurs](Container-Security/translations/README.fr.md)

<a id="category-06"></a>
## Ingénierie sociale

- [🎣 Fiche pratique du hameçonnage (phishing)](Social-Engineering/translations/Phishing.fr.md)
- [🎭 Fiche pratique du prétextage (pretexting)](Social-Engineering/translations/Pretexting.fr.md)
- [🎭 Fiches pratiques d’ingénierie sociale](Social-Engineering/translations/README.fr.md)

<a id="category-07"></a>
## Modèles de rapports

- [📝 Modèle de rapport de test d’intrusion](Reporting/translations/Pentest-Report-Template.fr.md)
- [🐛 Modèle de rapport de bug bounty](Reporting/translations/Bug-Bounty-Report-Template.fr.md)
- [📊 Modèle de synthèse pour la direction](Reporting/translations/Executive-Summary-Template.fr.md)

<a id="category-08"></a>
## OSINT et sources ouvertes

- [👤 OSINT : recherche de personnes](OSINT/translations/People-Search.fr.md)
- [📧 Fiche pratique d’OSINT sur les adresses électroniques](OSINT/translations/Email-OSINT.fr.md)
- [📱 OSINT sur les réseaux sociaux](OSINT/translations/Social-Media-OSINT.fr.md)
- [🌐 OSINT sur les domaines et adresses IP](OSINT/translations/Domain-IP-OSINT.fr.md)
- [🖼️ OSINT sur les images](OSINT/translations/Image-OSINT.fr.md)
- [🔍 Fiche pratique OSINT (renseignement de sources ouvertes)](OSINT/translations/README.fr.md)

<a id="category-09"></a>
## Tests d’intrusion réseau

- [🔍 Fiche pratique de scan de ports](Network-Pentesting/translations/Port-Scanning.fr.md)
- [📂 Fiche pratique d’énumération réseau](Network-Pentesting/translations/Network-Enumeration.fr.md)
- [🕵️ Attaques MITM (interception par un intermédiaire)](Network-Pentesting/translations/MITM-Attacks.fr.md)
- [💥 Fiche pratique d’exploitation des services](Network-Pentesting/translations/Service-Exploitation.fr.md)
- [🌐 Fiche pratique de test d’intrusion réseau](Network-Pentesting/translations/README.fr.md)

<a id="category-10"></a>
## Guides CTF

- [🌐 Fiche pratique des épreuves web en CTF](CTF/translations/Web-CTF.fr.md)
- [🔐 Fiche pratique de cryptographie pour les CTF](CTF/translations/Crypto-CTF.fr.md)
- [🔄 Fiche pratique de rétro-ingénierie pour les CTF](CTF/translations/Reverse-Engineering-CTF.fr.md)
- [🔬 Fiche pratique d’investigation numérique pour les CTF](CTF/translations/Forensics-CTF.fr.md)
- [💥 Fiche pratique d’exploitation binaire (pwn) pour les CTF](CTF/translations/Pwn-CTF.fr.md)
- [🏁 Fiches pratiques pour les CTF](CTF/translations/README.fr.md)

<a id="category-11"></a>
## Sécurité de l’IoT

- [💾 Fiche pratique d’analyse de firmware](IoT-Hacking/translations/Firmware-Analysis.fr.md)
- [🔧 Fiche pratique de sécurité matérielle](IoT-Hacking/translations/Hardware-Hacking.fr.md)
- [📡 Fiche pratique de sécurité des objets connectés (IoT)](IoT-Hacking/translations/README.fr.md)

<a id="category-12"></a>
## Frameworks d’exploitation

- [🔴 Metasploit Framework — fiche pratique complète](Metasploit/translations/README.fr.md)
- [🎭 Meterpreter — fiche pratique complète](Metasploit/translations/Meterpreter.fr.md)
- [🔑 Mimikatz — fiche pratique complète](Mimikatz/translations/README.fr.md)
- [💻 PowerShell — fiche pratique complète pour les tests d’intrusion](PowerShell/translations/README.fr.md)
- [🐧 Commandes Linux et Bash — fiche complète pour les tests d’intrusion](Linux-Commands/translations/README.fr.md)

<a id="category-13"></a>
## Reconnaissance et analyse

- [🔍 Nmap — fiche pratique complète](Nmap/translations/README.fr.md)
- [🚀 Gobuster — fiche pratique complète](Gobuster/translations/README.fr.md)
- [🕷️ Nikto — fiche pratique complète](Nikto/translations/README.fr.md)

<a id="category-14"></a>
## Tests des applications web

- [💉 SQLMap — fiche pratique complète](SQLMap/translations/README.fr.md)
- [🔶 Burp Suite — fiche pratique complète](Burp-Suite/translations/README.fr.md)
- [⚡ OWASP ZAP — fiche pratique complète](OWASP-ZAP/translations/README.fr.md)

<a id="category-15"></a>
## Vérification et récupération des mots de passe

- [🔓 Hydra — fiche pratique complète](Hydra/translations/README.fr.md)
- [🔨 John the Ripper — fiche pratique complète](John-The-Ripper/translations/README.fr.md)
- [⚡ Hashcat — fiche pratique complète](Hashcat/translations/README.fr.md)

<a id="category-16"></a>
## Analyse réseau

- [🦈 Wireshark — fiche pratique complète](Wireshark/translations/README.fr.md)
- [📡 tcpdump - fiche pratique complète](tcpdump/translations/README.fr.md)

<a id="category-17"></a>
## Bug bounty

- [🐛 Méthodologie de recherche en bug bounty](Bug-Bounty-Methodology/translations/README.fr.md)
- [🎯 Nuclei — fiche pratique complète](Nuclei/translations/README.fr.md)
- [🚀 ffuf — fiche pratique complète](ffuf/translations/README.fr.md)
- [🔍 Subfinder — fiche pratique complète](Subfinder/translations/README.fr.md)
- [🌐 httpx — fiche pratique complète](httpx/translations/README.fr.md)
- [🌐 Amass — cartographie de la surface d’attaque](Amass/translations/README.fr.md)
- [🔗 GAU — collecte d’URL avec Get All URLs](GAU/translations/README.fr.md)
- [⚔️ Katana — robot d’exploration web de nouvelle génération](Katana/translations/README.fr.md)
- [🔍 Arjun — découverte de paramètres cachés](Arjun/translations/README.fr.md)
- [🦊 Dalfox — framework de détection des XSS](Dalfox/translations/README.fr.md)

<a id="category-18"></a>
## Collection de charges utiles

- [💉 Collection de charges utiles XSS](Payloads/translations/XSS.fr.md)
- [💉 Charges utiles d’injection SQL](Payloads/translations/SQLi.fr.md)
- [📂 Collection de charges utiles LFI](Payloads/translations/LFI.fr.md)
- [🔥 Collection de charges utiles SSTI](Payloads/translations/SSTI.fr.md)
- [💻 Charges utiles d’injection de commandes](Payloads/translations/Command-Injection.fr.md)
- [🍃 Charges utiles d’injection NoSQL](Payloads/translations/NoSQL-Injection.fr.md)
- [🔓 Charges utiles de désérialisation](Payloads/translations/Deserialization.fr.md)
- [🔌 Fiche pratique des attaques WebSocket](Payloads/translations/WebSocket-Attacks.fr.md)
- [📊 Fiche pratique des injections GraphQL](Payloads/translations/GraphQL-Injection.fr.md)

<a id="category-19"></a>
## Vulnérabilités web

- [🔌 Fiche pratique de test de sécurité des API](API-Security/translations/README.fr.md)
- [🔓 IDOR — référence directe non sécurisée à un objet](IDOR/translations/README.fr.md)
- [🌐 SSRF — falsification de requêtes côté serveur](SSRF/translations/README.fr.md)
- [📄 XXE — injection d’entités XML externes](XXE/translations/README.fr.md)
- [⚡ Fiche pratique sur les conditions de concurrence (race conditions)](Race-Conditions/translations/README.fr.md)
- [🔐 Fiche pratique du contournement de l’authentification](Auth-Bypass/translations/README.fr.md)
- [🌍 Fiche pratique des mauvaises configurations CORS](CORS/translations/README.fr.md)
- [🔀 Fiche pratique des redirections ouvertes](Open-Redirect/translations/README.fr.md)

<a id="category-20"></a>
## Techniques d’attaque avancées

- [🛡️ Fiche pratique de contournement des WAF](WAF-Bypass/translations/README.fr.md)
- [☁️ Fiche pratique sur le contournement de Cloudflare](Cloudflare-Bypass/translations/README.fr.md)
- [🎯 Fiche pratique de prise de contrôle de sous-domaines](Subdomain-Takeover/translations/README.fr.md)
- [💾 Aide-mémoire sur l’empoisonnement du cache web](Cache-Poisoning/translations/README.fr.md)
- [📦 Aide-mémoire sur le HTTP Request Smuggling](HTTP-Request-Smuggling/translations/README.fr.md)
- [🧬 Aide-mémoire sur la pollution de prototype](Prototype-Pollution/translations/README.fr.md)

<a id="category-21"></a>
## Dorking et OSINT

- [🔍 Google Dorking — aide-mémoire complet](Google-Dorking/translations/README.fr.md)
- [🌐 Shodan — Aide-mémoire complet](Shodan/translations/README.fr.md)
- [🐙 GitHub Dorking — aide-mémoire complet](GitHub-Dorking/translations/README.fr.md)

<a id="category-22"></a>
## Élévation de privilèges

- [🐧 Élévation de privilèges Linux — aide-mémoire complet](Linux-PrivEsc/translations/README.fr.md)
- [🪟 Élévation de privilèges Windows — aide-mémoire complet](Windows-PrivEsc/translations/README.fr.md)

<a id="category-23"></a>
## Investigation numérique

- [🧠 Volatility — aide-mémoire d’investigation mémoire](Volatility/translations/README.fr.md)
- [🔍 Autopsy — aide-mémoire de la plateforme d’investigation numérique](Autopsy/translations/README.fr.md)
- [📷 ExifTool — aide-mémoire d’extraction des métadonnées](ExifTool/translations/README.fr.md)
- [🔧 Binwalk — aide-mémoire d’analyse de firmware](Binwalk/translations/README.fr.md)

<a id="category-24"></a>
## Rétro-ingénierie

- [🔍 Ghidra — aide-mémoire de rétro-ingénierie](Ghidra/translations/README.fr.md)
- [🐛 GDB — aide-mémoire du débogueur GNU](GDB/translations/README.fr.md)
- [🔧 x64dbg — aide-mémoire du débogueur Windows](x64dbg/translations/README.fr.md)

<a id="category-25"></a>
## Sécurité WiFi

- [📶 Aircrack-ng — aide-mémoire de la suite de test de sécurité Wi-Fi](Aircrack-ng/translations/README.fr.md)
- [📶 Wifite — aide-mémoire d’audit WiFi automatisé](Wifite/translations/README.fr.md)
- [🦈 Bettercap — aide-mémoire du framework d’attaque réseau](Bettercap/translations/README.fr.md)

<a id="category-26"></a>
## Active Directory

- [🏢 Méthodologie d’attaque Active Directory](AD-Attack-Methodology/translations/README.fr.md)
- [🩸 BloodHound — visualisation des chemins d’attaque Active Directory](BloodHound/translations/README.fr.md)
- [🐍 Impacket — boîte à outils Python pour les attaques AD](Impacket/translations/README.fr.md)
- [🗡️ CrackMapExec — boîte à outils polyvalente pour Active Directory](CrackMapExec/translations/README.fr.md)
- [🎫 Rubeus — boîte à outils d’abus de Kerberos](Rubeus/translations/README.fr.md)
- [⚡ PowerView — énumération AD avec PowerShell](PowerView/translations/README.fr.md)
- [🎣 Responder — empoisonnement LLMNR/NBT-NS](Responder/translations/README.fr.md)
- [😈 Evil-WinRM — console Windows à distance](Evil-WinRM/translations/README.fr.md)
- [🔑 Kerbrute — énumération des utilisateurs Kerberos](Kerbrute/translations/README.fr.md)

<a id="category-27"></a>
## Ressources

- [📚 Listes de mots (wordlists) — guide de référence complet](Wordlists/translations/README.fr.md)
- [🐉 Outils Kali Linux — référence complète (600+ outils)](Kali-Linux-Tools/translations/README.fr.md)

## Utiliser les guides

Choisissez une catégorie, puis ouvrez un guide. Adaptez les exemples à votre laboratoire : les versions, les prérequis et les autorisations peuvent varier. Les noms des outils, les options, les chemins et les termes techniques nécessaires conservent leur forme d’origine. Pour une consultation hors ligne, téléchargez ou clonez le dépôt.

```bash
git clone https://github.com/Ilias1988/Hacking-Cheatsheets.git
cd Hacking-Cheatsheets
```

## Contribuer

Signalez les erreurs de traduction dans les Issues et proposez vos corrections par pull request. Consultez d’abord les [consignes de contribution en anglais](CONTRIBUTING.md).

## Utilisation autorisée

Ces documents sont destinés à l’apprentissage et aux tests de sécurité autorisés. Utilisez les exemples uniquement sur vos propres systèmes ou avec une autorisation explicite.

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).

## Soutenir le projet

Si ces guides vous sont utiles, ajoutez une étoile au dépôt, partagez-le et signalez les erreurs.
