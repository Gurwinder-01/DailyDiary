# Four-Week Daily Industrial Training Diary – Cybersecurity

**Student Name:** Gurwinder Singh  
**Branch:** Computer Science and Engineering (CSE)  
**Branch Roll Number:** 2415094  
**University Roll Number:** 2434994  
**Training Organisation:** Sensation Software Solutions, Mohali  
**Training Domain:** Cybersecurity  
**Training Duration:** Four weeks

## Introduction

This diary presents a detailed day-wise draft of the topics associated with the four-week cybersecurity training. The 24 entries are a suggested arrangement of the topics supplied, not a verified attendance or teaching schedule. Enter the actual dates from Gurwinder Singh's own notebook or attendance record and edit any activity that was not personally covered.

Each day includes an objective, concept explanation, commands or key points, a suggested practical activity and a learning outcome. The included pictures are illustrative teaching examples only. They are not screenshots from Gurwinder's computer and are not evidence that commands were executed or results were obtained.

## Training Objectives

- Become familiar with Kali Linux and common Linux terminal operations.
- Understand Linux users, groups, file permissions, ownership and logs.
- Learn IP addressing, MAC addresses and the OSI reference model.
- Understand controlled cybersecurity lab environments.
- Become familiar with RustScan, Nmap, Wireshark and Burp Suite.
- Follow responsible practices when handling systems, credentials and captured data.

---

## Day 01 – Kali Linux and Terminal Familiarisation

**Date:** __________________

### Objective
Become familiar with the Kali Linux operating environment and understand why a command-line interface is useful during cybersecurity learning.

### Detailed explanation
Kali Linux is a Debian-based Linux distribution that includes tools used in security testing, digital forensics and network analysis. During this introductory session, the focus was on understanding the desktop, opening the terminal and recognising the shell prompt. The terminal accepts text commands and displays their output. The current user and working directory are useful pieces of information to check before carrying out any operation.

### Commands and key points
```bash
whoami
pwd
ls
```
- `whoami` displays the username of the active account.
- `pwd` prints the present working directory.
- `ls` lists files and folders in the current directory.

### Suggested practical activity
Open a terminal window. Run each command separately and read the result. Compare the directory shown by `pwd` with the folders listed by `ls`. Do not copy a sample output as if it came from your own computer.

### Illustrative sample image
![Day 01 illustrative sample](images/day-01.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
These commands form a foundation for later Linux work because they help a user understand which account is active and where commands will operate.

---

## Day 02 – Directory Navigation

**Date:** __________________

### Objective
Understand the Linux directory hierarchy and practise creating a dedicated location for training notes and temporary exercises.

### Detailed explanation
Linux stores files in a directory tree that begins at the root directory `/`. Users commonly work inside their home directory. Creating a separate practice folder helps keep training files organised and reduces the risk of accidentally changing system files.

### Commands and key points
```bash
mkdir lab-notes
cd lab-notes
pwd
ls
```
- `mkdir` creates a new directory.
- `cd` changes the current directory.
- `pwd` confirms the current location.
- `ls` shows the directory contents.

### Suggested practical activity
Create the folder in a location where you have permission. Enter it with `cd`, confirm the path with `pwd`, and check its contents with `ls`. If the folder already exists, choose another practice name rather than deleting anything important.

### Illustrative sample image
![Day 02 illustrative sample](images/day-02.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned to organise a workspace and move between directories safely.

---

## Day 03 – Creating and Reading Text Files

**Date:** __________________

### Objective
Practise basic file creation and learn how terminal output can be redirected into a text file.

### Detailed explanation
Text files are often used for notes, configuration and simple records. The `touch` command can create an empty file. The `echo` command prints text, while shell redirection can save that text. The single greater-than symbol replaces the file's existing content; the double greater-than symbol adds content to the end.

### Commands and key points
```bash
touch day-notes.txt
echo "Cybersecurity lab" > day-notes.txt
echo "Additional point" >> day-notes.txt
cat day-notes.txt
```
- `touch` creates an empty file if it does not exist.
- `>` redirects output and overwrites existing content.
- `>>` appends output.
- `cat` displays the file content.

### Suggested practical activity
Use a test file in the practice folder. Run the first `echo` command and view the file. Then run the append command and view it again. Observe how the content changes.

### Illustrative sample image
![Day 03 illustrative sample](images/day-03.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood the difference between creating a file, replacing its contents and appending new information.

---

## Day 04 – Command Help and Manual Pages

**Date:** __________________

### Objective
Learn how to find reliable information about Linux commands, their syntax and available options.

### Detailed explanation
Linux includes built-in help information and manual pages. These resources are useful when a command is unfamiliar or when a particular option is needed. The help output is usually brief, while a manual page may contain a fuller description, options and examples.

### Commands and key points
```bash
ls --help
man ls
whatis ls
```
- `--help` displays a short usage guide for many commands.
- `man` opens the manual page.
- `whatis` gives a short description when the manual database is available.

### Suggested practical activity
Read the help output for `ls`. Identify an option and explain what it does. Open the manual page and navigate through it; press `q` to exit the manual viewer.

### Illustrative sample image
![Day 04 illustrative sample](images/day-04.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned to consult local documentation instead of relying only on memorised commands.

---

## Day 05 – APT Package Management

**Date:** __________________

### Objective
Understand how software packages are searched, installed, upgraded and removed in Kali Linux.

### Detailed explanation
APT is the package-management system used by Debian-based distributions. It works with configured software repositories. Updating package lists refreshes information about available software; it does not by itself install every available update. Upgrading packages changes installed software and should be done carefully, especially in a managed training environment.

### Commands and key points
```bash
sudo apt update
sudo apt upgrade
apt search <package-name>
sudo apt install <package-name>
sudo apt remove <package-name>
sudo apt autoremove
```

### Suggested practical activity
Review what each command does. Search for a package to see how package information is displayed. Run commands that change the system only when instructed and authorised. Check the package name before installing or removing anything.

### Illustrative sample image
![Day 05 illustrative sample](images/day-05.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood the difference between refreshing package information, upgrading software and managing installed packages.

---

## Day 06 – Users and Groups

**Date:** __________________

### Objective
Understand how Linux identifies users and groups and how this information contributes to access control.

### Detailed explanation
Linux is a multi-user operating system. Each account has a user identity, and groups allow permissions to be assigned to collections of users. Knowing which account is active is important before running administrative commands or accessing protected files.

### Commands and key points
```bash
whoami
id
groups
```
- `whoami` prints the current username.
- `id` shows the user ID, primary group ID and supplementary groups.
- `groups` lists the groups associated with the current account.

### Suggested practical activity
Run the commands and compare the information. Notice that the numerical user and group IDs identify accounts internally. Do not change user membership unless the administrator or trainer has authorised it.

### Illustrative sample image
![Day 06 illustrative sample](images/day-06.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned how to inspect account identity and group membership in Linux.

---

## Day 07 – Linux File Permissions

**Date:** __________________

### Objective
Study how Linux permissions control reading, writing and executing files for the owner, group and other users.

### Detailed explanation
A standard Linux permission listing displays three groups of permission characters: owner, group and others. Each group can have read (`r`), write (`w`) and execute (`x`) permissions. Numeric modes represent combinations of these permissions: read is 4, write is 2 and execute is 1.

### Commands and key points
```bash
ls -l sample.txt
chmod 600 sample.txt
ls -l sample.txt
chmod 644 sample.txt
chmod u+x script.sh
```
- `600` gives the owner read and write access.
- `644` gives the owner read/write and group/others read access.
- `u+x` adds execute permission for the owner.

### Suggested practical activity
Use a temporary file. View its permissions before changing them, apply one mode, and view the result again. Avoid changing permissions on system files or shared files.

### Illustrative sample image
![Day 07 illustrative sample](images/day-07.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned how permission bits affect access to files and how `chmod` can change them.

---

## Day 08 – Ownership and File Metadata

**Date:** __________________

### Objective
Explore file metadata and understand the relationship between ownership, permissions and default file-creation settings.

### Detailed explanation
In Linux, files have an owner and an associated group. Metadata includes information such as file type, size, permissions and timestamps. The `umask` value influences the default permissions assigned when new files and directories are created. Changing ownership is an administrative action and should be done only when authorised.

### Commands and key points
```bash
stat sample.txt
umask
```
The `chown` command can change file ownership when the account has the required privileges.

### Suggested practical activity
Inspect a practice file using `stat`. Identify its size, file type and permission information. Run `umask` and discuss how a default mask affects permissions on newly created files.

### Illustrative sample image
![Day 08 illustrative sample](images/day-08.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned to inspect file metadata and gained an introductory understanding of ownership and default permissions.

---

## Day 09 – Linux System Logs

**Date:** __________________

### Objective
Understand why operating systems maintain logs and how logs help with troubleshooting and security monitoring.

### Detailed explanation
System logs record events produced by the operating system and services. Administrators may review them to investigate errors, service activity and authentication events. On many Linux systems, log files are stored in `/var/log`, although the exact files available depend on the distribution and logging configuration.

### Commands and key points
```bash
ls /var/log
tail -n 5 <log-file>
```
A log can be displayed with `cat` or inspected a few lines at a time with `tail`, provided the user has permission.

### Suggested practical activity
List the available log files on the training system. If instructed, view a permitted log and identify its timestamp and message fields. Do not copy sensitive log details into a public repository.

### Illustrative sample image
![Day 09 illustrative sample](images/day-09.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood how logs support system administration, troubleshooting and security review.

---

## Day 10 – Live Log Monitoring and SSH

**Date:** __________________

### Objective
Review methods for monitoring new log entries and learn the purpose of Secure Shell (SSH).

### Detailed explanation
The `tail -f` command follows a file as new lines are added. On systems using systemd, `journalctl` can display the system journal and filter entries by service. SSH provides encrypted remote terminal access, but a connection should only be made to a host and account for which permission has been provided.

### Commands and key points
```bash
tail -f <log-file>
journalctl -n 20
journalctl -f
journalctl -u ssh
ssh -V
```

### Suggested practical activity
Use only logs that you are allowed to view. Review the SSH version information or discuss the login process using the approved lab details. Never include passwords or private keys in notes or screenshots.

### Illustrative sample image
![Day 10 illustrative sample](images/day-10.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned introductory log-monitoring methods and understood SSH as an encrypted remote-access protocol.

---

## Day 11 – IPv4 and IPv6 Addressing

**Date:** __________________

### Objective
Understand the purpose of IP addressing and compare the address formats used by IPv4 and IPv6.

### Detailed explanation
An IP address is a logical address used to identify an interface for communication across networks. IPv4 uses 32 bits and is commonly written as four decimal numbers separated by dots. IPv6 uses 128 bits and is written as groups of hexadecimal digits separated by colons. IPv6 provides a much larger address space.

### Commands and key points
```text
Example IPv4: 192.168.1.10
Example IPv6: 2001:db8::10
```
These are documentation examples, not the user's actual network addresses.

### Suggested practical activity
Review the two formats and identify which uses dotted-decimal notation and which uses colon-separated hexadecimal groups. Do not publish private network details unless required and approved.

### Illustrative sample image
![Day 11 illustrative sample](images/day-11.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood the basic purpose and format differences between IPv4 and IPv6.

---

## Day 12 – Traditional IPv4 Classes and MAC Address

**Date:** __________________

### Objective
Study the historical IPv4 class model and distinguish an IP address from a MAC address.

### Detailed explanation
The traditional classful model divided IPv4 addresses into Classes A, B, C, D and E. Classes A, B and C were associated with different network sizes, Class D with multicast and Class E with experimental use. Modern networks generally use Classless Inter-Domain Routing (CIDR), so the old class model is mainly useful for understanding networking history. A MAC address is associated with a network interface at the link layer.

### Commands and key points
```text
Traditional classes:
A – large historical network range
B – medium historical network range
C – smaller historical network range
D – multicast
E – experimental

Example MAC format:
00:11:22:33:44:55
```

### Suggested practical activity
Prepare a revision table of the five classes using the training notes. Explain that an IP address is a logical network-layer address while a MAC address is used for link-layer delivery.

### Illustrative sample image
![Day 12 illustrative sample](images/day-12.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned the traditional class categories and the different roles of IP and MAC addressing.

---

## Day 13 – OSI Reference Model

**Date:** __________________

### Objective
Understand the seven layers of the OSI model and how the model helps describe network communication.

### Detailed explanation
The OSI model is a conceptual framework that divides network communication into seven layers. Each layer describes a different set of responsibilities. The model is useful when learning protocols and discussing where a network problem may occur.

### Commands and key points
```text
7. Application
6. Presentation
5. Session
4. Transport
3. Network
2. Data Link
1. Physical
```
- Physical: signals and transmission media.
- Data Link: frames and local-link delivery.
- Network: logical addressing and routing.
- Transport: end-to-end transport.
- Session: communication-session management.
- Presentation: data representation.
- Application: services used by applications.

### Suggested practical activity
Write the layers in order and explain each in one sentence. Use the same layer names as the course material.

### Illustrative sample image
![Day 13 illustrative sample](images/day-13.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Developed a structured understanding of network communication and a framework for discussing troubleshooting.

---

## Day 14 – Metasploitable 2 and Lab Safety

**Date:** __________________

### Objective
Learn about Metasploitable 2 as an intentionally vulnerable virtual machine used for controlled cybersecurity education.

### Detailed explanation
Metasploitable 2 is designed to provide a practice target containing intentionally vulnerable services. It allows learners to understand security concepts in a lab rather than testing unknown real-world systems. Because it is deliberately vulnerable, it should be isolated from public and untrusted networks. Virtualisation allows a guest operating system to run inside a host computer.

### Commands and key points
```text
Lab review checklist:
[ ] Training target confirmed
[ ] Virtual machine identified
[ ] Network isolation checked
[ ] Scope approved by trainer
```

### Suggested practical activity
Review the lab setup and confirm which virtual machine is the authorised target. Do not connect an intentionally vulnerable system to a public network or scan systems outside the approved scope.

### Illustrative sample image
![Day 14 illustrative sample](images/day-14.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood the purpose of a vulnerable practice machine and why lab isolation is essential.

---

## Day 15 – TryHackMe and OpenVPN

**Date:** __________________

### Objective
Understand the role of TryHackMe as a guided cybersecurity learning platform and OpenVPN as a way to connect to designated training networks.

### Detailed explanation
Online training platforms can provide structured rooms and exercises. Some lab environments require a VPN connection so that a learner can reach private lab machines. A VPN profile may contain sensitive configuration information, certificates or keys. Such files should be stored securely and never uploaded to a public GitHub repository.

### Commands and key points
```text
Training connection checklist:
1. Sign in to the approved learning platform.
2. Read the lab connection instructions.
3. Use only the supplied VPN profile.
4. Confirm the lab connection as instructed.
5. Disconnect when the session is complete.
```

### Suggested practical activity
Follow the platform's own instructions and use only the profile issued for the training environment. Do not share `.ovpn` files, credentials, keys or tokens.

### Illustrative sample image
![Day 15 illustrative sample](images/day-15.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned how guided online labs and VPN connectivity support controlled cybersecurity practice.

---

## Day 16 – RustScan and Port Discovery

**Date:** __________________

### Objective
Understand RustScan's role in identifying open ports on a target that has been explicitly approved for assessment.

### Detailed explanation
A port is a numbered endpoint used by network services. Port discovery helps identify which ports on an authorised system are accepting connections. RustScan is a tool designed for fast port discovery and is often used as part of a broader assessment workflow. Discovering a port does not by itself prove that a service is vulnerable.

### Commands and key points
```bash
rustscan --version
```
Use a scan command only when the trainer has provided an approved target and scope. Record the exact command and actual result if a scan was genuinely performed.

### Suggested practical activity
Review the RustScan project information and setup instructions. Do not invent target addresses, open ports or scan results for the diary.

### Illustrative sample image
![Day 16 illustrative sample](images/day-16.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood the general purpose of RustScan and the role of port discovery in an authorised assessment.

---

## Day 17 – TAR and ZIP Archive Handling

**Date:** __________________

### Objective
Learn to identify common archive formats and understand safe extraction of downloaded training resources.

### Detailed explanation
An archive packages one or more files into a single file. TAR is commonly used to bundle files and directories, while ZIP is a widely used compressed archive format. Before extracting an archive, it is good practice to identify the file type and choose a suitable destination folder.

### Commands and key points
```bash
file training-files.tar
file notes.zip
```
The `file` command attempts to identify the type of a file from its contents.

### Suggested practical activity
Inspect the archive type and check the destination folder before extraction. Do not run unknown scripts or executables just because they are inside an archive.

### Illustrative sample image
![Day 17 illustrative sample](images/day-17.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned to recognise TAR and ZIP files and handle downloaded resources more carefully.

---

## Day 18 – SSH Remote Login

**Date:** __________________

### Objective
Review SSH as a method for encrypted remote login and understand the information needed to establish a connection.

### Detailed explanation
SSH is commonly used by administrators to access remote Linux systems through an encrypted session. A connection normally requires a hostname or IP address, a username and an approved authentication method. Host authenticity should be checked, and passwords or private keys should not be exposed in screenshots or source-control repositories.

### Commands and key points
```bash
ssh -V
ssh username@approved-lab-host
```
The second line is a syntax example only. Replace it only with details supplied for an authorised lab.

### Suggested practical activity
Review the SSH login process actually used in the training, if any. Do not include real hostnames, passwords, keys or sensitive connection details in a public diary.

### Illustrative sample image
![Day 18 illustrative sample](images/day-18.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Reinforced the purpose of SSH in secure remote administration and the need to protect authentication information.

---

## Day 19 – VSFTPD and FTP Services

**Date:** __________________

### Objective
Understand VSFTPD and the purpose of FTP server software in file-transfer environments.

### Detailed explanation
VSFTPD stands for Very Secure FTP Daemon. It is an FTP server implementation. FTP is used to transfer files between a client and a server. Traditional FTP does not encrypt credentials and data by default, so secure deployment requires careful configuration and consideration of encrypted alternatives.

### Commands and key points
```text
Service studied: VSFTPD
Full form: Very Secure FTP Daemon
Role: FTP server software
Protocol concept: file transfer between client and server
```

### Suggested practical activity
Discuss the difference between an FTP client and server and identify why services exposed to a network should be configured and monitored carefully.

### Illustrative sample image
![Day 19 illustrative sample](images/day-19.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood the purpose of VSFTPD and basic security concerns related to file-transfer services.

---

## Day 20 – Nmap and Telnet

**Date:** __________________

### Objective
Learn the introductory purpose of Nmap for network discovery and Telnet as a remote terminal protocol.

### Detailed explanation
Nmap is used to discover hosts and examine ports and service information within an approved scope. The results depend on the target, network conditions and scan options. Telnet provides remote terminal communication but does not provide the same encryption protections as SSH. Testing must only be performed against systems for which explicit permission has been granted.

### Commands and key points
```bash
nmap --version
telnet
```
These commands illustrate tool/version or client invocation only; they do not represent a completed scan or connection.

### Suggested practical activity
Review the Nmap and Telnet concepts. If a scan was actually performed, record the authorised target, command and genuine output in a private or approved report. Do not invent open ports or findings.

### Illustrative sample image
![Day 20 illustrative sample](images/day-20.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned the role of Nmap in network assessment and the security limitations of Telnet.

---

## Day 21 – Wireless Networking and Wi-Fi Security

**Date:** __________________

### Objective
Understand basic wireless interface terminology and the importance of protecting Wi-Fi networks.

### Detailed explanation
Wireless adapters allow a computer to communicate over Wi-Fi. Linux interface names depend on the device and system configuration; `wlan0` is one possible name but is not universal. Wi-Fi security mechanisms help control network access and protect wireless communication. Any wireless assessment requires permission from the network owner.

### Commands and key points
```text
Possible interface name: wlan0
Purpose: wireless network interface

Remember:
- interface names vary
- test only an authorised network
- never publish Wi-Fi passwords
```

### Suggested practical activity
Review the interface name shown in the authorised lab, if one was demonstrated. Do not attempt to obtain another person's Wi-Fi password or test a network without permission.

### Illustrative sample image
![Day 21 illustrative sample](images/day-21.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Developed introductory awareness of wireless interfaces and responsible Wi-Fi security assessment.

---

## Day 22 – Wireshark Packet Capture and Inspection

**Date:** __________________

### Objective
Study Wireshark as a network protocol analyser and understand the basic stages of packet capture and inspection.

### Detailed explanation
A packet capture records network traffic visible to the selected interface or capture source. Wireshark displays captured packets in a packet list. Selecting a packet allows inspection of protocol layers and fields. Packet captures can contain private information, so only authorised lab traffic or supplied sample captures should be used.

### Commands and key points
```text
Wireshark display-filter example:
icmp

Common packet-list fields:
No. | Time | Source | Destination | Protocol | Length
```

### Suggested practical activity
Open a permitted sample capture or approved lab capture. Identify the packet list and packet-details areas. Do not publish captures that contain credentials, personal data or other people's private traffic.

### Illustrative sample image
![Day 22 illustrative sample](images/day-22.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Learned how packet inspection can help explain network communication and support troubleshooting and security monitoring.

---

## Day 23 – Burp Suite and Web Traffic Inspection

**Date:** __________________

### Objective
Understand the introductory role of Burp Suite in authorised web application testing and learn the basic structure of HTTP requests and responses.

### Detailed explanation
Burp Suite includes tools for observing and testing web application traffic. An intercepting proxy can sit between a browser and an application so that requests and responses can be inspected. An HTTP request can contain a method, path, headers and body. A response contains a status code, headers and content. Testing must be limited to applications where permission has been granted.

### Commands and key points
```http
GET / HTTP/1.1
Host: example.test

HTTP/1.1 200 OK
Content-Type: text/html
```

### Suggested practical activity
Use a designated training application or authorised lab. Do not intercept traffic from other users, submit real credentials to an untrusted target or test a website without permission.

### Illustrative sample image
![Day 23 illustrative sample](images/day-23.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Understood how Burp Suite can help inspect web requests and responses in a controlled testing environment.

---

## Day 24 – Revision and Consolidation

**Date:** __________________

### Objective
Review the main subject areas covered during the four-week training and identify concepts that need further practice.

### Detailed explanation
The final review brings together Linux fundamentals, networking, controlled lab environments, scanning concepts, remote access, packet analysis and web traffic inspection. Revisiting the purpose and limitations of each tool helps distinguish learning exercises from actual security findings.

### Commands and key points
```text
Revision checklist:
[ ] Linux commands, files and permissions
[ ] Users, groups and system logs
[ ] IPv4, IPv6, MAC and OSI model
[ ] Metasploitable 2 and TryHackMe
[ ] OpenVPN, RustScan and Nmap
[ ] SSH, VSFTPD and Telnet
[ ] Wireless concepts and Wireshark
[ ] Burp Suite and HTTP requests
```

### Suggested practical activity
Compare this diary with the student's own notebook and attendance. Add genuine trainer feedback, questions resolved or additional activities. Remove anything that was not covered.

### Illustrative sample image
![Day 24 illustrative sample](images/day-24.png)

> **Important:** This image is an illustrative sample created for explanation. It is not a genuine screenshot, actual command output, scan result or training evidence.

### Learning outcome
Consolidated the topics and recognised the importance of responsible testing, accurate documentation and continued learning.

---

## Overall Learning Outcomes

The four-week topics introduced Linux system usage, networking fundamentals and selected cybersecurity tools. The diary covers terminal operations, file management, permissions, logs, IP addressing, the OSI model, controlled lab environments, port discovery, remote access, packet analysis and web request inspection.

## Final Reflection

The training topics provided an opportunity to connect classroom concepts with cybersecurity learning workflows. They increased familiarity with Linux and networking terminology and introduced tools used in controlled security environments. The sessions also highlighted the importance of working within an approved scope, protecting credentials and sensitive information, and recording only genuine observations.

## Verification Before Submission

- Enter actual dates from Gurwinder Singh's own attendance or notebook.
- Confirm that the daily distribution matches the activities actually covered.
- Remove or revise any topic or activity that was not personally studied.
- Replace illustrative pictures with genuine screenshots if practical evidence is required.
- Do not claim successful scans, discovered vulnerabilities or completed security tests without evidence and authorisation.
- Never upload VPN profiles, passwords, private keys, access tokens, private traffic captures or confidential company information.
- Use security tools only on approved lab systems and networks.

## Tools and Topics Index

Kali Linux · Linux terminal · APT · users and groups · file permissions · system logs · SSH · IPv4 · IPv6 · MAC address · OSI model · Metasploitable 2 · TryHackMe · OpenVPN · RustScan · TAR and ZIP · VSFTPD · Nmap · Telnet · wireless networking · Wireshark · Burp Suite
