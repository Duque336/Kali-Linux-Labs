Metasploitable 2 Exploitation Lab
Objective

Conduct reconnaissance, service enumeration, and initial exploitation attempts against a deliberately vulnerable Metasploitable 2 virtual machine using Kali Linux.

This lab focuses on methodology:
Recon → Enumeration → Vulnerability Research → Exploitation Attempt → Analysis
Lab Environment

Attacker Machine:

    Kali Linux

Target Machine:

    Metasploitable 2

    Target IP: 192.168.56.103

Both machines configured on the same host-only network.
Phase 1 – Reconnaissance
Basic Scan

Command used:

nmap 192.168.56.103

Result:
Multiple open ports identified including FTP (21), HTTP (80), SMB (139/445), and others.
Version Detection Scan

nmap -sV 192.168.56.103

Key Findings:

    FTP: vsftpd 2.3.4

    HTTP: Apache 2.2.x

    SMB: Samba 3.0.20 (if confirmed in your output)

    Additional legacy services present

Observation:
Target is running outdated services typical of intentionally vulnerable environments.
Phase 2 – FTP Enumeration

Connected using:

ftp 192.168.56.103

Anonymous login successful.

Commands executed:

    ls

    pwd

Observation:
Anonymous access enabled. Directory listing empty. Indicates misconfiguration but limited file exposure.
Phase 3 – Exploit Research

Used searchsploit and Metasploit framework to investigate vsftpd 2.3.4.

Loaded module:

exploit/unix/ftp/vsftpd_234_backdoor

Set RHOSTS and executed.

Result:
Exploit completed, but no session was created.

Analysis:
Not all vsftpd 2.3.4 builds contain the historical backdoor. Version number alone does not guarantee exploitability.

Key lesson:
Vulnerability validation is critical before assuming compromise.
Skills Practiced

    Network reconnaissance with Nmap

    Service version detection

    FTP enumeration

    Metasploit module usage

    Interpreting exploit failure conditions

    Analytical pivoting

Next Steps

    SMB enumeration using enum4linux

    Web application enumeration (dirb/gobuster)

    Testing Samba 3.0.20 exploit module

    Exploring DVWA vulnerabilities

