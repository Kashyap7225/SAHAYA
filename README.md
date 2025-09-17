# SAHAYA
Web Penetration Testing Tool
A comprehensive terminal-based penetration testing tool built with Python and urwid for web application security assessment.

##  Features

- **Automated Comprehensive Scanning** - Multi-phase reconnaissance and vulnerability assessment
- **Network Reconnaissance** - Port scanning, service detection, and network discovery
- **Web Application Testing** - Directory bruteforcing, vulnerability scanning, and payload testing
- **Custom Command Management** - Save and organize your custom penetration testing commands
- **Detailed Reporting** - Export results in JSON, HTML, and text formats
- **Interactive TUI** - Clean terminal user interface with keyboard shortcuts

##  Table of Contents

- [Installation](#installation)
- [Usage](#usage)
- [Features Overview](#features-overview)
- [Configuration](#configuration)
- [Disclaimer](#disclaimer)

##  Installation

### Prerequisites

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install Python 3 and pip
sudo apt install -y python3 python3-pip

# Install required penetration testing tools
sudo apt install -y nmap gobuster nikto sqlmap hydra ffuf whatweb masscan
```

### Install SAHAYA

1. Clone the repository:
```bash
git clone https://github.com/yourusername/sahaya.git
cd sahaya
```

2. Make the script executable:
```bash
chmod +x sahaya.py
```

3. (Optional) Install system-wide:
```bash
sudo python3 sahaya.py --install
sudo python3 sahaya.py --uninstall  # Remove system installation
```

##  Usage

### Basic Usage

```bash
# Run SAHAYA
python3 sahaya.py

# Or if installed system-wide
sahaya
```

### Keyboard Shortcuts

- **Numbers 1-5**: Quick access to main menu options
- **q**: Quit the application
- **Navigation**: Use arrow keys to navigate menus

##  Features Overview

### 1. Automated Comprehensive Scan
- Network discovery with nmap
- Port scanning and service detection
- Web technology identification
- Vulnerability scanning with Nikto
- Directory enumeration with Gobuster

### 2. Reconnaissance & Scanning
- **Network Port Scanning**: Quick, service detection, and full scans
- **Directory Bruteforce**: Multiple wordlist options with Gobuster/FFUF
- **Subdomain Enumeration**: Integration with subfinder and amass
- **DNS/WHOIS/Wayback**: Complete domain intelligence gathering
- **Technology Detection**: Web technology fingerprinting

### 3. Specialized Testing
- **Web Vulnerability Scans**: Nikto, WhatWeb, SSL testing
- **SQL Injection**: Automated SQLMap integration
- **Payload Testing**: XSS, LFI, Command Injection payloads

### 4. Exploitation & Access
- **Password Attacks**: Hydra integration for brute force attacks
- **Payload Generation**: Reverse shell commands and msfvenom samples
- **Custom Commands**: Save and manage your own testing commands

### 5. Reporting & Miscellaneous
- **Export Options**: JSON, HTML, and text reports
- **System Information**: Tool availability and system status
- **Cheatsheets**: Quick reference for common commands

##  Configuration

SAHAYA creates configuration files in the repository directory:

- `sahaya_config.json`: Custom commands and settings
- `saved/`: Directory for output files and reports
- `saved/reports.txt`: Main report file
- `saved/activity_YYYYMMDD.log`: Daily activity logs

### Wordlist Configuration

Edit the wordlist paths in the script or use default locations:
- Small: `/usr/share/dirb/wordlists/common.txt`
- Medium: `/usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt`
- Large: `/usr/share/seclists/Discovery/Web-Content/big.txt`
- RockYou: `/usr/share/wordlists/rockyou.txt`

### Development Setup

```bash
git clone https://github.com/yourusername/sahaya.git
cd sahaya
pip3 install -r requirements-dev.txt
```

##  Disclaimer

**IMPORTANT: This tool is for educational and authorized testing purposes only.**

- Only use this tool on systems you own or have explicit written permission to test
- Unauthorized access to computer systems is illegal and unethical
- Users are responsible for complying with all applicable laws and regulations
- The authors are not responsible for any misuse or damage caused by this tool

### Ethical Use Guidelines

1. **Always obtain proper authorization** before testing any system
2. **Respect scope limitations** defined in your testing agreement
3. **Document your testing** and report vulnerabilities responsibly
4. **Follow responsible disclosure** practices
5. **Comply with local laws** and regulations

##  Troubleshooting

### Common Issues

1. **Missing tools error**: Install the required penetration testing tools using apt
2. **Permission denied**: Run with appropriate permissions or use sudo for system installation
3. **Wordlist not found**: Update wordlist paths in the configuration
4. **Terminal display issues**: Ensure your terminal supports urwid and has adequate size

### Support

If you encounter issues:
1. Check the [Issues](https://github.com/yourusername/sahaya/issues) page
2. Create a new issue with detailed information
3. Include system information and error messages

##  Screenshots

```
     ██      ███████      ██
   ████    ██     ██    ████
 █████   ██   S A H A Y A  ██   █████
   ████    ██     ██    ████
     ██      ███████      ██

                v2.0

[1] Automated Comprehensive Scan
[2] RECONNAISSANCE & SCANNING
[3] SPECIALIZED TESTING
[4] EXPLOITATION & ACCESS
[5] REPORTING & MISCELLANEOUS
```

##  Acknowledgments

- Built with Python and urwid
- Integrates with industry-standard penetration testing tools
- Inspired by the need for efficient security testing workflows

---
