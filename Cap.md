# Hack The Box - Cap Walkthrough

## Introduction

This document explains how I solved the Cap machine on Hack The Box.

My objective was to understand how to investigate an unknown machine, identify security weaknesses, gain initial access and escalate privileges to the root user.

This exercise was performed in an authorized HTB lab environment for educational purposes.

---

## Step 1: Verify VPN Connection

Before accessing the target machine, I needed to make sure that my Kali machine was connected to the Hack The Box VPN.

```bash
ip addr show tun0
```

### Command Explanation

- `ip` : A Linux command used to inspect and manage network interfaces.
- `addr` : Displays IP address information.
- `show` : Displays the requested information.
- `tun0` : The virtual network interface created by the VPN.

### My Understanding

When I connected to the HTB VPN, a virtual network interface called `tun0` was created.

I checked whether this interface had an IP address and was active.

This confirmed that my VPN tunnel was established.

---

## Step 2: Find Open Ports

I wanted to understand which network services were running on the target machine.

For this, I performed a port scan using Nmap.

```bash
nmap -p- --open -T4 <TARGET_IP>
```

### Command Explanation

- `nmap` : A tool used to scan networks and discover available services.
- `-p-` : Scan all TCP ports from 1 to 65535.
- `--open` : Show ports that are open or possibly open.
- `-T4` : Perform the scan using a faster timing configuration.
- `<TARGET_IP>` : IP address of the target machine.

### Result

I discovered three open TCP ports.

| Port | Service | Purpose               |
| ---- | ------- | --------------------- |
| 21   | FTP     | File transfer         |
| 22   | SSH     | Remote machine access |
| 80   | HTTP    | Web application       |

### My Understanding

A port is like a communication door through which a computer accepts network connections.

An open port means that a service is available to communicate with.

It does not necessarily mean that the service is vulnerable.

Since port 80 was open, I decided to investigate the web application first.

---

## Step 3: Explore the Web Application

I opened the target IP address in my browser.

```text
http://<TARGET_IP>
```

I discovered that the web application provided functionality to view and download network packet capture files.

These files had a `.pcap` extension.

A PCAP file contains recorded network traffic.

I noticed that the downloadable resources were identified using numbers.

I decided to investigate the download functionality.

```bash
curl -I http://<TARGET_IP>/download/1
```

### Command Explanation

- `curl` : A command-line tool used to communicate with servers.
- `-I` : Sends an HTTP HEAD request and displays response headers.
- `/download/1` : The particular resource I wanted to investigate.

### My Understanding

An HTTP response contains headers and may contain a body.

Headers provide information about the response, while the body contains the actual content.

I used `curl -I` because I wanted information about the downloadable file without downloading its contents through curl.

Some important headers were:

| Header              | Meaning                                 |
| ------------------- | --------------------------------------- |
| Content-Type        | Type of content being returned          |
| Content-Length      | Size of the response body               |
| Content-Disposition | Information about the downloadable file |
| Server              | Reported server software                |
| Last-Modified       | When the resource was last modified     |

I discovered that the application was returning PCAP files.

---

## Step 4: Locate the Downloaded Files

I downloaded several PCAP files using the browser.

I then moved into my Downloads directory.

```bash
cd ~/Downloads
```

### Command Explanation

- `cd` : Change the current directory.
- `~` : Represents my home directory.
- `~/Downloads` : The Downloads directory inside my home directory.

I listed the available files.

```bash
ls
```

### Command Explanation

- `ls` : Displays files and directories in the current directory.

I found multiple downloaded PCAP files.

---

## Step 5: Check Whether the PCAP Files Contained Useful Data

Before opening each capture, I wanted to know how many packets it contained.

I used a tool called `capinfos`.

```bash
capinfos 1.pcap
```

### Command Explanation

- `capinfos` : Displays information about a packet capture file.
- `1.pcap` : The file I wanted to inspect.

The command displayed information such as:

- Number of packets
- File size
- Capture duration
- First packet timestamp
- Last packet timestamp
- Average packet size

### Result

The first capture contained zero packets.

Although it was a valid PCAP file, it contained no recorded network traffic.

I investigated another capture.

```bash
capinfos '2(1).pcap'
```

The single quotes ensure that the parentheses in the filename are treated as normal characters.

This capture contained one packet.

### My Understanding

A PCAP file is not necessarily useful just because it exists.

It may contain hundreds of packets, a single packet or no packets at all.

Therefore, checking the capture information before analysing it can save time.

---

## Step 6: Understand the Captured Network Traffic

I used TShark to inspect the packet inside the capture.

TShark is the command-line version of Wireshark.

### Display Captured Packets

```bash
tshark -r '2(1).pcap'
```

### Command Explanation

- `tshark` : A command-line network packet analysis tool.
- `-r` : Read packets from an existing capture file.
- `'2(1).pcap'` : The capture file to analyse.

This command displayed a short summary of the captured packet.

I discovered that it was a TCP acknowledgement packet.

It did not contain application data.

### Display Detailed Packet Information

```bash
tshark -r '2(1).pcap' -V
```

### Command Explanation

- `-V` : Display detailed information about every packet.

This allowed me to inspect:

- Source IP address
- Destination IP address
- Source port
- Destination port
- TCP flags
- Sequence number
- Acknowledgement number
- Protocol headers

### Display Raw Packet Data

```bash
tshark -r '2(1).pcap' -x
```

### Command Explanation

- `-x` : Displays the raw packet bytes in hexadecimal and ASCII format.

I could also combine both options.

```bash
tshark -r '2(1).pcap' -V -x
```

This displays detailed protocol information along with the raw packet bytes.

### My Understanding

Not every network packet carries useful application data.

Some packets are simply used to establish, maintain or close a network connection.

A TCP acknowledgement packet can confirm that data was received without carrying new application data itself.

---

## Step 7: Automatically Search Multiple PCAP Files

Instead of manually inspecting each capture, I decided to check all PCAP files for TCP packets containing data.

```bash
for f in *.pcap; do
    echo "=== $f ==="
    tshark -r "$f" -Y 'tcp.len > 0'
done
```

### Command Explanation

#### `for f in *.pcap`

Find every file in the current directory that ends with `.pcap`.

Store each filename temporarily inside a variable called `f`.

#### `do`

Marks the beginning of the commands that will run for each file.

#### `echo "=== $f ==="`

Prints the current filename so I know which file is being analysed.

#### `tshark -r "$f"`

Reads the current PCAP file.

The double quotes ensure that filenames containing spaces or special characters are handled correctly.

#### `-Y`

Applies a Wireshark display filter.

#### `'tcp.len > 0'`

Display only TCP packets that contain a nonzero amount of TCP payload data.

#### `done`

Marks the end of the loop.

### My Understanding

Shell scripting allows me to automate repetitive tasks.

Instead of running the same command separately for every file, I can use a loop.

However, the captures available at this point did not contain matching TCP payloads.

---

## Step 8: Discover an Earlier Packet Capture

While investigating the web application, I obtained an earlier capture called `0.pcap`.

I checked its information.

```bash
capinfos 0.pcap
```

### Result

This file contained 72 packets.

Unlike the previous captures, it contained a considerable amount of recorded network traffic.

I decided to investigate this capture further.

### Security Concept: IDOR

IDOR stands for Insecure Direct Object Reference.

Suppose an application uses a number to identify a resource.

Changing the number should not allow someone to access resources they are not authorized to view.

The application must check whether the requesting user has permission to access that particular resource.

In this lab, an earlier network capture was accessible through the application's download functionality.

This demonstrated the importance of proper access control.

---

## Step 9: Identify the Protocols Inside the Capture

Before examining individual packets, I wanted to understand what types of network traffic were present.

```bash
tshark -r 0.pcap -q -z io,phs
```

### Command Explanation

- `tshark` : Network packet analysis tool.
- `-r 0.pcap` : Read the capture file.
- `-q` : Suppress the normal packet-by-packet output.
- `-z` : Generate statistics.
- `io,phs` : Generate protocol hierarchy statistics.

### Result

The capture contained HTTP and FTP traffic.

### My Understanding

A large packet capture can contain many different protocols.

Protocol hierarchy statistics help me understand the contents of a capture before inspecting individual packets.

Since FTP is an unencrypted protocol, I decided to investigate the FTP traffic first.

---

## Step 10: Analyse FTP Traffic

```bash
tshark -r 0.pcap -Y 'ftp'
```

### Command Explanation

- `-r 0.pcap` : Read the capture file.
- `-Y 'ftp'` : Display only packets recognized as FTP traffic.

I observed several FTP commands inside the capture.

| FTP Command | Meaning                                                 |
| ----------- | ------------------------------------------------------- |
| USER        | Supplies a username                                     |
| PASS        | Supplies a password                                     |
| SYST        | Requests information about the FTP server system        |
| PORT        | Specifies an endpoint for an active FTP data connection |
| LIST        | Requests a directory listing                            |
| TYPE        | Sets the file transfer representation                   |
| RETR        | Requests a file from the server                         |
| QUIT        | Closes the FTP session                                  |

### Observation

The packet capture contained an FTP authentication exchange.

The authentication information was visible in plain text.

### Why Was This Possible?

Standard FTP does not encrypt its control connection.

This means that usernames, passwords and other commands can be visible inside captured network traffic.

### My Understanding

Sensitive information should never be transmitted using unencrypted protocols.

Secure file transfer alternatives include:

- SFTP
- FTPS
- SCP, where appropriate

---

## Step 11: Analyse HTTP Traffic

I also inspected the HTTP traffic inside the same capture.

```bash
tshark -r 0.pcap -Y 'http'
```

### Command Explanation

- `-r 0.pcap` : Read the given capture file.
- `-Y 'http'` : Display only packets recognized as HTTP traffic.

This allowed me to observe HTTP requests and responses.

I could inspect:

- Request methods
- Requested resource paths
- HTTP status codes
- Client and server communication

### My Understanding

Display filters help me focus on a particular protocol instead of examining every packet in the capture.

---

## Step 12: Analyse the Capture Using Wireshark

I also opened the capture in Wireshark.

```bash
wireshark 0.pcap
```

### Command Explanation

- `wireshark` : A graphical network packet analysis application.
- `0.pcap` : The capture file to open.

### Wireshark vs TShark

| Wireshark                        | TShark                             |
| -------------------------------- | ---------------------------------- |
| Graphical interface              | Command-line interface             |
| Useful for visual investigation  | Useful for automation              |
| Interactive packet inspection    | Scriptable packet analysis         |
| Can follow network conversations | Can extract and filter information |

### My Understanding

Wireshark is useful when I want to investigate packets visually.

TShark is useful when I want to process captures quickly or automate repetitive tasks.

---

## Step 13: Establish an SSH Connection

During the FTP analysis, I discovered authentication information.

The same credentials were accepted by the SSH service on the authorized lab machine.

```bash
ssh <USERNAME>@<TARGET_IP>
```

### Command Explanation

- `ssh` : Secure Shell client used to access remote machines.
- `<USERNAME>` : The remote user's account name.
- `@` : Separates the username from the machine address.
- `<TARGET_IP>` : Address of the remote machine.

SSH requested authentication.

After successful authentication, I obtained a shell on the target machine.

### My Understanding

SSH allows me to execute commands on another machine through an encrypted connection.

This exercise also demonstrated the danger of credential reuse.

If the same password is used for multiple services, compromising one service may compromise another.

---

## Step 14: Understand My Current Access

After logging in, I wanted to understand which user account I was using and what permissions I had.

```bash
id
```

### Command Explanation

The `id` command displays:

- UID: User ID
- GID: Primary group ID
- Supplementary groups

### My Understanding

Linux uses numeric identifiers internally to identify users and groups.

A UID of 0 represents the root user.

At this stage, I was logged in as an ordinary user, not root.

---

## Step 15: Explore the Current Directory

I checked my current working directory.

```bash
pwd
```

### Command Explanation

- `pwd` : Print Working Directory.

This displays the absolute path of the directory I am currently working in.

I then listed its contents.

```bash
ls -la
```

### Command Explanation

- `ls` : List directory contents.
- `-l` : Display information in long format.
- `-a` : Include hidden files and directories.

The long format displays information such as:

- File permissions
- File owner
- File group
- File size
- Modification date
- Filename

I discovered the user flag.

```bash
cat user.txt
```

### Command Explanation

- `cat` : Displays the contents of a file.
- `user.txt` : The file whose contents I wanted to read.

At this point, I had completed the ordinary-user access portion of the lab.

---

## Step 16: Understand Linux Capabilities

My next objective was to understand how Linux permissions were configured on the target machine.

Linux capabilities divide many of the root user's powerful permissions into smaller permissions.

Instead of giving a program complete root privileges, Linux can grant it a specific capability.

Some examples are:

| Capability           | Purpose                                    |
| -------------------- | ------------------------------------------ |
| CAP_NET_RAW          | Allows the use of raw and packet sockets   |
| CAP_NET_BIND_SERVICE | Allows binding to privileged network ports |
| CAP_NET_ADMIN        | Allows network administration operations   |
| CAP_SETUID           | Allows manipulation of process user IDs    |

Capabilities are useful because programs may need special permissions without needing complete root access.

However, incorrectly configured capabilities can create serious security vulnerabilities.

---

## Step 17: Enumerate File Capabilities

I searched the filesystem for executables that had been assigned Linux capabilities.

```bash
getcap -r / 2>/dev/null
```

### Command Explanation

#### `getcap`

Displays the capabilities assigned to files.

#### `-r`

Search recursively through directories and their subdirectories.

#### `/`

Start searching from the root of the filesystem.

#### `2>`

Redirect standard error.

Linux uses three standard file descriptors:

| Descriptor | Meaning         |
| ---------- | --------------- |
| 0          | Standard input  |
| 1          | Standard output |
| 2          | Standard error  |

#### `/dev/null`

A special Linux device that discards any data written to it.

Therefore:

```bash
2>/dev/null
```

Discards error messages, such as permission-denied errors, while allowing normal results to remain visible.

### Observation

The Python interpreter had been assigned the `CAP_SETUID` capability.

### Why Was This Important?

Python is a general-purpose programming language.

It allows users to execute many different operating system operations.

Giving a general-purpose interpreter a sensitive capability violates the principle of least privilege unless that permission is specifically required and carefully controlled.

In this lab, the misconfigured capability created a local privilege escalation vulnerability.

---

## Step 18: Privilege Escalation

The Python interpreter's incorrectly configured capability allowed its process to change its user ID.

In the authorized lab, I used this capability to obtain a root shell.

```bash
/usr/bin/python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

### Command Explanation

#### `/usr/bin/python3.8`

The absolute path to the Python interpreter.

#### `-c`

Tells Python to execute the supplied code directly.

#### `import os`

Imports Python's operating system module.

This module provides functionality for interacting with the operating system.

#### `os.setuid(0)`

Requests a change of the process user ID to 0.

UID 0 represents the root user in Linux.

#### `os.system("/bin/bash")`

Runs the Bash shell using the process's current permissions.

### My Understanding

An ordinary Python interpreter cannot normally change its user ID to root.

This worked in the lab because the interpreter had been incorrectly granted the `CAP_SETUID` capability.

The underlying vulnerability was the permission configuration, not Python itself.

---

## Step 19: Verify Root Access

I verified my identity after privilege escalation.

```bash
whoami && id
```

### Command Explanation

- `whoami` : Displays the effective username.
- `&&` : Executes the next command only if the previous command succeeds.
- `id` : Displays user and group identity information.

### Result

```text
root
uid=0(root)
```

This confirmed that my process was running with root user privileges.

The group identity still belonged to the original user.

### My Understanding

I should always verify my actual permissions instead of assuming that privilege escalation was successful.

---

## Step 20: Read the Root Flag

I navigated to the root user's home directory.

```bash
cd /root
```

I listed its contents.

```bash
ls
```

I then read the root flag.

```bash
cat root.txt
```

This completed the Hack The Box lab.

---

## Complete Methodology

The following was my overall approach:

1. Connect to the HTB VPN.
2. Verify the VPN network interface.
3. Scan all TCP ports.
4. Identify available network services.
5. Explore the web application.
6. Investigate its download functionality.
7. Obtain packet capture files.
8. Check the contents of the captures.
9. Identify useful network protocols.
10. Discover sensitive information in unencrypted FTP traffic.
11. Establish authenticated SSH access.
12. Identify the current Linux user.
13. Explore accessible files.
14. Enumerate Linux file capabilities.
15. Identify an insecure capability configuration.
16. Perform privilege escalation in the lab.
17. Verify root access.
18. Read the root flag.

---

## Security Weaknesses Identified

| Weakness                    | Security Impact                         |
| --------------------------- | --------------------------------------- |
| Broken access control       | Unauthorized access to network captures |
| Unencrypted FTP             | Exposure of authentication information  |
| Credential reuse            | Compromise of multiple services         |
| Insecure Linux capabilities | Local privilege escalation              |

---

## Tools I Learned

| Tool      | Purpose                                                    |
| --------- | ---------------------------------------------------------- |
| ip        | Inspect network interfaces                                 |
| Nmap      | Discover open ports                                        |
| cURL      | Inspect HTTP communication                                 |
| capinfos  | Inspect packet capture metadata                            |
| TShark    | Analyse packets through the command line                   |
| Wireshark | Analyse packets through a graphical interface              |
| SSH       | Access remote machines                                     |
| getcap    | Enumerate Linux file capabilities                          |
| Python    | Execute Python code and interact with the operating system |

---

## Linux Commands I Learned

| Command | Purpose                                  |
| ------- | ---------------------------------------- |
| pwd     | Display the current directory            |
| cd      | Change the current directory             |
| ls      | List directory contents                  |
| ls -la  | List file details including hidden files |
| cat     | Display file contents                    |
| echo    | Print text                               |
| id      | Display user and group identities        |
| whoami  | Display the effective username           |

---

## Linux Shell Concepts I Learned

| Concept       | Meaning                                                   |
| ------------- | --------------------------------------------------------- |
| `~`           | Current user's home directory                             |
| `/`           | Root directory of the filesystem                          |
| `..`          | Parent directory                                          |
| `*`           | Wildcard used to match filenames                          |
| `$variable`   | Access the value of a variable                            |
| `&&`          | Execute the next command if the previous command succeeds |
| `2>`          | Redirect standard error                                   |
| `/dev/null`   | Discard data                                              |
| `for`         | Repeat commands using a loop                              |
| Single quotes | Preserve literal text                                     |
| Double quotes | Preserve text while allowing variable expansion           |

---

## Key Takeaways

This lab taught me that penetration testing is primarily a process of investigation.

I did not initially know which weakness would allow me to access the machine.

Each observation helped determine my next step.

Open ports helped me identify available services.

The web application led me to packet captures.

The packet captures revealed sensitive authentication information.

SSH provided ordinary-user access.

Linux capability enumeration revealed a privilege escalation vulnerability.

The most important lesson was understanding why each command was being executed, rather than simply memorizing commands.

---

## Disclaimer

This walkthrough documents my learning experience in an authorized Hack The Box lab.

The techniques described here should only be used in environments where explicit permission has been granted.

## Attack Methodology

```mermaid
flowchart TD

    A[VPN Connectivity]
    B[Network Reconnaissance]
    C[Service Discovery]
    D[Web Application Enumeration]
    E[Packet Capture Analysis]
    F[Sensitive Information Discovery]
    G[Initial SSH Access]
    H[Local Enumeration]
    I[Privilege Escalation]
    J[Root Access]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J

    style A fill:#166534,color:#fff
    style B fill:#1d4ed8,color:#fff
    style C fill:#1d4ed8,color:#fff
    style D fill:#1d4ed8,color:#fff
    style E fill:#7e22ce,color:#fff
    style F fill:#b45309,color:#fff
    style G fill:#0f766e,color:#fff
    style H fill:#0f766e,color:#fff
    style I fill:#b91c1c,color:#fff
    style J fill:#166534,color:#fff
```
