# 🔴 Hacking Cheatsheets — 简体中文版

[🇬🇧 English](README.md) • [🇬🇷 Ελληνικά](README.el.md) • [🇹🇷 Türkçe](README.tr.md) • [🇮🇹 Italiano](README.it.md) • [🇩🇪 Deutsch](README.de.md) • [🇷🇺 Русский](README.ru.md) • [🇫🇷 Français](README.fr.md) • [🇪🇸 Español](README.es.md) • [🇵🇹 Português (Portugal)](README.pt.md) • [🌐 العربية](README.ar.md) • [🇨🇳 简体中文](README.zh-CN.md) • [🇳🇴 Norsk (Bokmål)](README.nb.md)

面向渗透测试、防御安全、CTF 练习和网络安全工具的实用参考指南。本页汇总了从英文翻译的全部 127 份文档，涵盖 77 个主题文件夹。

## 📚 DaySec 网络安全词汇表

阅读本仓库的速查表或漏洞公告时，可以查阅 [DaySec 网络安全词汇表](https://daysec.org/glossary/)。词汇表收录 CVE、CVSS、CSP 和 JWT 等 172 个英文术语，支持按缩写或全称搜索、按主题筛选，也可通过 A–Z 索引浏览。

## 📋 分类目录

- [攻击方法论（Kill Chain）](#category-01)
- [蓝队与防御安全](#category-02)
- [云安全](#category-03)
- [移动应用安全](#category-04)
- [容器安全](#category-05)
- [社会工程学](#category-06)
- [报告模板](#category-07)
- [开源情报（OSINT）](#category-08)
- [网络渗透测试](#category-09)
- [CTF 参考指南](#category-10)
- [物联网安全](#category-11)
- [漏洞利用框架](#category-12)
- [信息收集与扫描](#category-13)
- [Web 应用安全测试](#category-14)
- [密码审计与恢复](#category-15)
- [网络分析](#category-16)
- [漏洞赏金](#category-17)
- [Payload 集合](#category-18)
- [Web 漏洞](#category-19)
- [高级攻击技术](#category-20)
- [高级搜索与 OSINT](#category-21)
- [权限提升](#category-22)
- [数字取证](#category-23)
- [逆向工程](#category-24)
- [WiFi 安全](#category-25)
- [Active Directory](#category-26)
- [资源](#category-27)

<a id="category-01"></a>
## 攻击方法论（Kill Chain）

- [🚪 阶段 1：初始访问（Initial Access）](Attack-Methodology/translations/01-Initial-Access.zh-CN.md)
- [🔍 阶段 2：发现与枚举（Discovery / Enumeration）](Attack-Methodology/translations/02-Enumeration.zh-CN.md)
- [⬆️ 阶段 3：权限提升（Privilege Escalation）](Attack-Methodology/translations/03-Privilege-Escalation.zh-CN.md)
- [➡️ 阶段 4：横向移动（Lateral Movement）](Attack-Methodology/translations/04-Lateral-Movement.zh-CN.md)
- [🔒 阶段 5：持久化（Persistence）](Attack-Methodology/translations/05-Persistence.zh-CN.md)
- [🛡️ 阶段 6：防御规避（Defense Evasion）](Attack-Methodology/translations/06-Defense-Evasion.zh-CN.md)
- [🎯 阶段 7：达成攻击目标（Actions on Objectives）](Attack-Methodology/translations/07-Actions-Objectives.zh-CN.md)
- [🎯 攻击方法论：攻击链（Kill Chain）](Attack-Methodology/translations/README.zh-CN.md)

<a id="category-02"></a>
## 蓝队与防御安全

- [🚨 事件响应速查表](Blue-Team/translations/Incident-Response.zh-CN.md)
- [📊 日志分析速查表](Blue-Team/translations/Log-Analysis.zh-CN.md)
- [📈 SIEM 检测速查表](Blue-Team/translations/SIEM-Detection.zh-CN.md)
- [🎯 威胁狩猎速查表](Blue-Team/translations/Threat-Hunting.zh-CN.md)
- [🔒 系统加固速查表](Blue-Team/translations/Hardening.zh-CN.md)
- [📝 Sigma 规则速查表](Blue-Team/translations/Sigma-Rules.zh-CN.md)
- [🔬 YARA 规则速查表](Blue-Team/translations/YARA-Rules.zh-CN.md)
- [🛡️ 蓝队速查表](Blue-Team/translations/README.zh-CN.md)

<a id="category-03"></a>
## 云安全

- [🟠 AWS 渗透测试速查表](Cloud-Security/translations/AWS-Pentesting.zh-CN.md)
- [🔵 Azure 渗透测试速查表](Cloud-Security/translations/Azure-Pentesting.zh-CN.md)
- [🔴 GCP 渗透测试速查表](Cloud-Security/translations/GCP-Pentesting.zh-CN.md)
- [☁️ 云安全速查表](Cloud-Security/translations/README.zh-CN.md)

<a id="category-04"></a>
## 移动应用安全

- [🤖 Android 渗透测试速查表](Mobile-Security/translations/Android-Pentesting.zh-CN.md)
- [🍎 iOS 渗透测试速查表](Mobile-Security/translations/iOS-Pentesting.zh-CN.md)
- [📱 移动安全速查表](Mobile-Security/translations/README.zh-CN.md)

<a id="category-05"></a>
## 容器安全

- [🐳 Docker 渗透测试速查表](Container-Security/translations/Docker-Pentesting.zh-CN.md)
- [☸️ Kubernetes 渗透测试速查表](Container-Security/translations/Kubernetes-Pentesting.zh-CN.md)
- [🐳 容器安全速查表](Container-Security/translations/README.zh-CN.md)

<a id="category-06"></a>
## 社会工程学

- [🎣 网络钓鱼速查表](Social-Engineering/translations/Phishing.zh-CN.md)
- [🎭 借口伪装速查表](Social-Engineering/translations/Pretexting.zh-CN.md)
- [🎭 社会工程学速查表](Social-Engineering/translations/README.zh-CN.md)

<a id="category-07"></a>
## 报告模板

- [📝 渗透测试报告模板](Reporting/translations/Pentest-Report-Template.zh-CN.md)
- [🐛 漏洞赏金报告模板](Reporting/translations/Bug-Bounty-Report-Template.zh-CN.md)
- [📊 管理层摘要模板](Reporting/translations/Executive-Summary-Template.zh-CN.md)

<a id="category-08"></a>
## 开源情报（OSINT）

- [👤 人员搜索 OSINT](OSINT/translations/People-Search.zh-CN.md)
- [📧 电子邮件 OSINT 速查表](OSINT/translations/Email-OSINT.zh-CN.md)
- [📱 社交媒体 OSINT](OSINT/translations/Social-Media-OSINT.zh-CN.md)
- [🌐 域名与 IP 开源情报](OSINT/translations/Domain-IP-OSINT.zh-CN.md)
- [🖼️ 图像 OSINT](OSINT/translations/Image-OSINT.zh-CN.md)
- [🔍 OSINT（开源情报）速查表](OSINT/translations/README.zh-CN.md)

<a id="category-09"></a>
## 网络渗透测试

- [🔍 端口扫描速查表](Network-Pentesting/translations/Port-Scanning.zh-CN.md)
- [📂 网络枚举速查表](Network-Pentesting/translations/Network-Enumeration.zh-CN.md)
- [🕵️ MITM（Man-in-the-Middle，中间人）攻击](Network-Pentesting/translations/MITM-Attacks.zh-CN.md)
- [💥 服务漏洞利用速查表](Network-Pentesting/translations/Service-Exploitation.zh-CN.md)
- [🌐 网络渗透测试速查表](Network-Pentesting/translations/README.zh-CN.md)

<a id="category-10"></a>
## CTF 参考指南

- [🌐 Web CTF 速查表](CTF/translations/Web-CTF.zh-CN.md)
- [🔐 密码学 CTF 速查表](CTF/translations/Crypto-CTF.zh-CN.md)
- [🔄 逆向工程 CTF 速查表](CTF/translations/Reverse-Engineering-CTF.zh-CN.md)
- [🔬 数字取证 CTF 速查表](CTF/translations/Forensics-CTF.zh-CN.md)
- [💥 Pwn／二进制利用 CTF 速查表](CTF/translations/Pwn-CTF.zh-CN.md)
- [🏁 CTF 速查表](CTF/translations/README.zh-CN.md)

<a id="category-11"></a>
## 物联网安全

- [💾 固件分析速查表](IoT-Hacking/translations/Firmware-Analysis.zh-CN.md)
- [🔧 硬件安全测试速查表](IoT-Hacking/translations/Hardware-Hacking.zh-CN.md)
- [📡 IoT（物联网）安全测试速查表](IoT-Hacking/translations/README.zh-CN.md)

<a id="category-12"></a>
## 漏洞利用框架

- [🔴 Metasploit Framework 完整速查表](Metasploit/translations/README.zh-CN.md)
- [🎭 Meterpreter 完整速查表](Metasploit/translations/Meterpreter.zh-CN.md)
- [🔑 Mimikatz 完整速查表](Mimikatz/translations/README.zh-CN.md)
- [💻 PowerShell 渗透测试完整速查表](PowerShell/translations/README.zh-CN.md)
- [🐧 Linux 命令与 Bash——渗透测试完整速查表](Linux-Commands/translations/README.zh-CN.md)

<a id="category-13"></a>
## 信息收集与扫描

- [🔍 Nmap 完整速查表](Nmap/translations/README.zh-CN.md)
- [🚀 Gobuster——完整速查表](Gobuster/translations/README.zh-CN.md)
- [🕷️ Nikto 完整速查表](Nikto/translations/README.zh-CN.md)

<a id="category-14"></a>
## Web 应用安全测试

- [💉 SQLMap 完整速查表](SQLMap/translations/README.zh-CN.md)
- [🔶 Burp Suite——完整速查表](Burp-Suite/translations/README.zh-CN.md)
- [⚡ OWASP ZAP 完整速查表](OWASP-ZAP/translations/README.zh-CN.md)

<a id="category-15"></a>
## 密码审计与恢复

- [🔓 Hydra 完整速查表](Hydra/translations/README.zh-CN.md)
- [🔨 John the Ripper——完整速查表](John-The-Ripper/translations/README.zh-CN.md)
- [⚡ Hashcat 完整速查表](Hashcat/translations/README.zh-CN.md)

<a id="category-16"></a>
## 网络分析

- [🦈 Wireshark——完整速查表](Wireshark/translations/README.zh-CN.md)
- [📡 tcpdump 完整速查表](tcpdump/translations/README.zh-CN.md)

<a id="category-17"></a>
## 漏洞赏金

- [🐛 漏洞赏金方法论](Bug-Bounty-Methodology/translations/README.zh-CN.md)
- [🎯 Nuclei 完整速查表](Nuclei/translations/README.zh-CN.md)
- [🚀 ffuf——完整速查表](ffuf/translations/README.zh-CN.md)
- [🔍 Subfinder 完整速查表](Subfinder/translations/README.zh-CN.md)
- [🌐 httpx 完整速查表](httpx/translations/README.zh-CN.md)
- [🌐 Amass - 攻击面测绘](Amass/translations/README.zh-CN.md)
- [🔗 GAU - 获取所有 URL（Get All URLs）](GAU/translations/README.zh-CN.md)
- [⚔️ Katana：新一代 Web 爬虫](Katana/translations/README.zh-CN.md)
- [🔍 Arjun - 隐藏参数发现](Arjun/translations/README.zh-CN.md)
- [🦊 Dalfox - XSS 扫描框架](Dalfox/translations/README.zh-CN.md)

<a id="category-18"></a>
## Payload 集合

- [💉 XSS（跨站脚本）载荷合集](Payloads/translations/XSS.zh-CN.md)
- [💉 SQL 注入载荷](Payloads/translations/SQLi.zh-CN.md)
- [📂 LFI（本地文件包含）载荷合集](Payloads/translations/LFI.zh-CN.md)
- [🔥 SSTI（服务端模板注入）载荷合集](Payloads/translations/SSTI.zh-CN.md)
- [💻 命令注入载荷](Payloads/translations/Command-Injection.zh-CN.md)
- [🍃 NoSQL 注入载荷](Payloads/translations/NoSQL-Injection.zh-CN.md)
- [🔓 反序列化载荷](Payloads/translations/Deserialization.zh-CN.md)
- [🔌 WebSocket 攻击速查表](Payloads/translations/WebSocket-Attacks.zh-CN.md)
- [📊 GraphQL 注入速查表](Payloads/translations/GraphQL-Injection.zh-CN.md)

<a id="category-19"></a>
## Web 漏洞

- [🔌 API 安全测试速查表](API-Security/translations/README.zh-CN.md)
- [🔓 IDOR - 不安全的直接对象引用](IDOR/translations/README.zh-CN.md)
- [🌐 SSRF：服务端请求伪造](SSRF/translations/README.zh-CN.md)
- [📄 XXE - XML 外部实体注入](XXE/translations/README.zh-CN.md)
- [⚡ 竞态条件速查表](Race-Conditions/translations/README.zh-CN.md)
- [🔐 身份验证绕过速查表](Auth-Bypass/translations/README.zh-CN.md)
- [🌍 CORS 配置错误速查表](CORS/translations/README.zh-CN.md)
- [🔀 开放重定向速查表](Open-Redirect/translations/README.zh-CN.md)

<a id="category-20"></a>
## 高级攻击技术

- [🛡️ WAF 绕过速查表](WAF-Bypass/translations/README.zh-CN.md)
- [☁️ Cloudflare 绕过测试速查表](Cloudflare-Bypass/translations/README.zh-CN.md)
- [🎯 子域名接管速查表](Subdomain-Takeover/translations/README.zh-CN.md)
- [💾 Web 缓存投毒速查表](Cache-Poisoning/translations/README.zh-CN.md)
- [📦 HTTP 请求走私速查表](HTTP-Request-Smuggling/translations/README.zh-CN.md)
- [🧬 原型污染速查表](Prototype-Pollution/translations/README.zh-CN.md)

<a id="category-21"></a>
## 高级搜索与 OSINT

- [🔍 Google Dorking 完整速查表](Google-Dorking/translations/README.zh-CN.md)
- [🌐 Shodan 完整速查表](Shodan/translations/README.zh-CN.md)
- [🐙 GitHub Dorking — 完整速查表](GitHub-Dorking/translations/README.zh-CN.md)

<a id="category-22"></a>
## 权限提升

- [🐧 Linux 权限提升完整速查表](Linux-PrivEsc/translations/README.zh-CN.md)
- [🪟 Windows 权限提升完整速查表](Windows-PrivEsc/translations/README.zh-CN.md)

<a id="category-23"></a>
## 数字取证

- [🧠 Volatility — 内存取证速查表](Volatility/translations/README.zh-CN.md)
- [🔍 Autopsy 数字取证平台速查表](Autopsy/translations/README.zh-CN.md)
- [📷 ExifTool 元数据提取速查表](ExifTool/translations/README.zh-CN.md)
- [🔧 Binwalk — 固件分析速查表](Binwalk/translations/README.zh-CN.md)

<a id="category-24"></a>
## 逆向工程

- [🔍 Ghidra 逆向工程速查表](Ghidra/translations/README.zh-CN.md)
- [🐛 GDB - GNU 调试器速查表](GDB/translations/README.zh-CN.md)
- [🔧 x64dbg — Windows 调试器速查表](x64dbg/translations/README.zh-CN.md)

<a id="category-25"></a>
## WiFi 安全

- [📶 Aircrack-ng Wi-Fi 安全测试套件速查表](Aircrack-ng/translations/README.zh-CN.md)
- [📶 Wifite 自动化 Wi-Fi 审计速查表](Wifite/translations/README.zh-CN.md)
- [🦈 Bettercap — 网络攻击框架速查表](Bettercap/translations/README.zh-CN.md)

<a id="category-26"></a>
## Active Directory

- [🏢 Active Directory 攻击方法](AD-Attack-Methodology/translations/README.zh-CN.md)
- [🩸 BloodHound：Active Directory 攻击路径可视化](BloodHound/translations/README.zh-CN.md)
- [🐍 Impacket — Python AD 攻击工具集](Impacket/translations/README.zh-CN.md)
- [🗡️ CrackMapExec：AD 渗透测试多功能工具](CrackMapExec/translations/README.zh-CN.md)
- [🎫 Rubeus：Kerberos 滥用工具集](Rubeus/translations/README.zh-CN.md)
- [⚡ PowerView - PowerShell AD 枚举](PowerView/translations/README.zh-CN.md)
- [🎣 Responder：LLMNR/NBT-NS 投毒](Responder/translations/README.zh-CN.md)
- [😈 Evil-WinRM：Windows 远程 Shell](Evil-WinRM/translations/README.zh-CN.md)
- [🔑 Kerbrute - Kerberos 用户枚举](Kerbrute/translations/README.zh-CN.md)

<a id="category-27"></a>
## 资源

- [📚 字典（Wordlists）完整参考指南](Wordlists/translations/README.zh-CN.md)
- [🐉 Kali Linux 工具：完整参考（600+ 项工具）](Kali-Linux-Tools/translations/README.zh-CN.md)

## 使用指南

先选择分类，再打开对应文档。请根据自己的实验环境调整示例：不同版本、前置条件和权限可能影响结果。工具名称、选项、路径及必要的技术术语保留原始形式。如需离线阅读，请下载或克隆仓库。

```bash
git clone https://github.com/Ilias1988/Hacking-Cheatsheets.git
cd Hacking-Cheatsheets
```

## 参与贡献

欢迎通过 Issues 报告翻译问题，并通过 pull request 提交改进。参与前请阅读[英文贡献指南](CONTRIBUTING.md)。

## 授权使用

本项目仅用于学习和经过授权的安全测试。请仅在自己的系统或获得明确授权的系统上使用示例。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。

## 支持项目

如果这些指南对你有帮助，欢迎为仓库加星、分享项目并反馈问题。
