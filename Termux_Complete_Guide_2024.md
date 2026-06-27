# Complete Termux Setup & Ethical Hacking Learning Guide 2024

**Last Updated:** June 27, 2024

---

## Table of Contents

1. [Ethical Hacking Learning Platforms](#ethical-hacking-learning-platforms)
2. [Essential Tools for Ethical Hacking](#essential-tools-for-ethical-hacking)
3. [Industry Certifications](#industry-certifications)
4. [Termux Installation & Setup](#termux-installation--setup)
5. [Programming Languages](#programming-languages)
6. [Development & Build Tools](#development--build-tools)
7. [Security Tools Installation](#security-tools-installation)
8. [System & Development Utilities](#system--development-utilities)
9. [Configuration & Customization](#configuration--customization)
10. [Practical Examples & Scripts](#practical-examples--scripts)
11. [Quick Reference](#quick-reference)

---

## Ethical Hacking Learning Platforms

### Hands-On Lab Environments

#### TryHackMe
- **URL:** https://tryhackme.com/
- **Description:** Gamified, browser-based labs perfect for beginners
- **Features:**
  - No setup needed
  - Structured learning paths
  - Job-ready training
  - Real-world attack simulations
- **Best For:** Beginners and intermediates

#### Hack The Box
- **URL:** https://www.hackthebox.com/
- **Description:** Realistic hacking challenges from beginner to advanced
- **Features:**
  - HTB Academy for guided courses
  - Realistic machine hacking experience
  - Community-driven challenges
- **Best For:** Intermediate to advanced users

#### LetsDefend
- **Description:** Blue team (defense) and SOC analyst training
- **Features:**
  - Incident response practice
  - Real SOC tools
  - Log analysis training
- **Best For:** Those interested in defensive security

#### PortSwigger Academy
- **URL:** https://portswigger.net/web-security
- **Description:** Web application security and vulnerability testing
- **Features:**
  - Free interactive labs
  - Real-world web vulnerabilities
  - Certificate upon completion
- **Best For:** Web security specialists

#### VulnHub
- **URL:** https://www.vulnhub.com/
- **Description:** Downloadable vulnerable machines
- **Features:**
  - Practice in your own environment
  - Various difficulty levels
  - Community challenges
- **Best For:** Self-paced learners

### Structured Online Courses

#### Udemy
- Budget-friendly: $10-15 per course
- Popular: "Learn Ethical Hacking from Scratch"
- Lifetime access to course materials

#### Coursera
- University-backed programs
- Certifications available
- Mix of free and paid options

#### Cybrary
- Free and paid courses
- Mapped to industry certifications
- Flexible scheduling

#### SANS Institute
- Premium professional training
- High reputation
- High cost ($3,000-8,000+)

---

## Essential Tools for Ethical Hacking

### Network Tools
| Tool | Purpose |
|------|---------|
| Nmap | Network scanning and enumeration |
| Netcat | Network connections and data transfer |
| Wireshark | Network packet analysis |
| tcpdump | Network packet capture |
| arp-scan | ARP scanning |
| whois | Domain information lookup |
| traceroute | Network route tracing |

### Exploitation & Penetration Testing
| Tool | Purpose |
|------|---------|
| Metasploit | Exploit development and delivery |
| SQLmap | SQL injection automated testing |
| Hydra | Password cracking (brute force) |
| John the Ripper | Password cracking |
| Hashcat | GPU password cracking |
| Impacket | Network protocol attacks |

### Web Security
| Tool | Purpose |
|------|---------|
| Burp Suite | Web vulnerability testing |
| OWASP ZAP | Web security scanning |
| Gobuster | Directory brute-forcing |
| Dirbuster | Web directory scanner |

### Wireless Security
| Tool | Purpose |
|------|---------|
| Aircrack-ng | WiFi security testing |

### Operating Systems
| OS | Features |
|---|----------|
| Kali Linux | Pre-installed penetration testing tools |
| Parrot OS | Security-focused Linux |
| BackBox Linux | Penetration testing platform |

---

## Industry Certifications

### Entry-Level

#### Certified Ethical Hacker (CEH)
- **Provider:** EC-Council
- **Difficulty:** Intermediate
- **Cost:** $500-1000
- **Recognition:** Widely recognized globally
- **Best For:** Career entry into ethical hacking

#### CompTIA Pentest+
- **Provider:** CompTIA
- **Difficulty:** Intermediate
- **Cost:** $300-400
- **Recognition:** Vendor neutral, military friendly
- **Best For:** Foundational penetration testing

#### eJPT (Junior Penetration Tester)
- **Provider:** INE
- **Difficulty:** Beginner
- **Cost:** $200
- **Recognition:** Growing industry recognition
- **Best For:** True beginners

### Advanced

#### Offensive Security Certified Professional (OSCP)
- **Provider:** Offensive Security
- **Difficulty:** Expert (challenging hands-on exam)
- **Cost:** $900-1200
- **Recognition:** Highly respected, gold standard
- **Best For:** Penetration testing professionals

#### GIAC Penetration Tester (GPEN)
- **Provider:** SANS
- **Difficulty:** Advanced
- **Cost:** $3,000-8,000+
- **Recognition:** Highest tier, rigorous
- **Best For:** Senior penetration testers

#### OSWE (Offensive Security Web Expert)
- **Provider:** Offensive Security
- **Specialization:** Web application security
- **Difficulty:** Expert
- **Best For:** Web security specialists

### Recommended Learning Path
1. Start: CEH or CompTIA Pentest+ or eJPT
2. Intermediate: Complete HTB/TryHackMe challenges
3. Advanced: Pursue OSCP or GPEN

---

## Termux Installation & Setup

### Step 1: Install Termux

**IMPORTANT:** Download from F-Droid, not Google Play Store (outdated)

1. Visit https://f-droid.org/packages/com.termux/
2. Download and install Termux
3. Launch the app

### Step 2: Initial System Setup

```bash
# Update all packages
pkg update && pkg upgrade -y

# Add additional repositories
pkg install x11-repo  # For graphical applications
```

### Step 3: Essential Base Tools

```bash
# Core utilities
pkg install -y \
  git \
  wget \
  curl \
  zip \
  unzip \
  tar \
  nano \
  vim \
  openssh
```

---

## Programming Languages

### Python 3 (Most Popular)
```bash
# Install Python
pkg install python python-pip

# Verify installation
python3 --version
pip --version

# Upgrade pip
pip install --upgrade pip

# Install common packages
pip install requests beautifulsoup4 paramiko flask django numpy pandas matplotlib
```

### Node.js & npm
```bash
# Install Node.js
pkg install nodejs

# Verify installation
node --version
npm --version

# Install popular packages
npm install -g express typescript ts-node
```

### Java (OpenJDK 17)
```bash
# Install Java
pkg install openjdk-17

# Verify installation
java -version
javac -version
```

### C/C++
```bash
# Install compiler and tools
pkg install clang make

# Verify installation
clang --version
make --version
```

### Go
```bash
# Install Go
pkg install golang

# Verify installation
go version

# Set up Go workspace
mkdir -p ~/go/{bin,src,pkg}
export GOPATH=~/go
```

### Rust
```bash
# Install Rust
pkg install rust

# Verify installation
rustc --version
cargo --version
```

### Ruby (Optional)
```bash
# Install Ruby
pkg install ruby

# Verify installation
ruby --version
```

---

## Development & Build Tools

### Build Tools
```bash
# Install essential build tools
pkg install build-essential

# Includes: gcc, g++, make, and other utilities
```

### Version Control
```bash
# Git is already installed, configure it
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Generate SSH keys for GitHub/GitLab
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa
```

### Package Managers

#### Python Package Manager (pip)
```bash
# Upgrade pip
pip install --upgrade pip

# Install packages
pip install flask django requests beautifulsoup4

# Create virtual environment
pip install virtualenv
python -m virtualenv myenv
source myenv/bin/activate
```

#### Node Package Manager (npm)
```bash
# npm comes with Node.js
# Update npm
npm install -g npm

# Install global packages
npm install -g typescript ts-node express-generator
```

---

## Security Tools Installation

### Network Reconnaissance
```bash
# Nmap - Network scanning
pkg install nmap

# Usage examples
nmap -sV target.com           # Service version detection
nmap -p 1-65535 localhost     # Scan all ports
nmap -A target.com            # Aggressive scan
nmap -O target.com            # OS detection
```

### Penetration Testing
```bash
# SQLmap - SQL injection testing
pkg install sqlmap

# Usage
sqlmap -u "http://target.com/page.php?id=1" --dbs

# Hydra - Password cracking
pkg install hydra

# Usage
hydra -l admin -P wordlist.txt http-post://target.com/login

# John the Ripper - Password hashing
pkg install john

# Hashcat - GPU password cracking
pkg install hashcat
```

### Network Analysis
```bash
# Tcpdump - Packet capture
pkg install tcpdump

# Usage
tcpdump -i eth0 -w capture.pcap

# Netcat - Network utility
pkg install netcat

# Usage (listen on port)
nc -l -p 5555

# ARP Scan
pkg install arp-scan

# Usage
arp-scan --localnet
```

### Information Gathering
```bash
# Whois - Domain information
pkg install whois

# Usage
whois example.com

# Traceroute - Network route
pkg install traceroute

# Usage
traceroute example.com
```

### Wireless Security
```bash
# Aircrack-ng - WiFi security
pkg install aircrack-ng

# Note: Limited functionality on most Android devices
```

---

## System & Development Utilities

### System Monitoring
```bash
# htop - Interactive system monitor
pkg install htop

# neofetch - System information display
pkg install neofetch

# Usage
htop
neofetch
```

### Terminal Enhancement
```bash
# tmux - Terminal multiplexer
pkg install tmux

# Usage
tmux new-session -s work
tmux attach-session -t work

# mc - File manager
pkg install mc

# Usage
mc
```

### Text Processing
```bash
# figlet - ASCII banners
pkg install figlet

# Usage
figlet "Hacking Tools"

# cowsay - ASCII art animal
pkg install cowsay

# Usage
cowsay "Hello World"
echo "Security is important" | cowsay
```

### Virtualization & Containers
```bash
# proot - Chroot-like environment
pkg install proot

# proot-distro - Linux distributions
pkg install proot-distro

# Install Ubuntu
proot-distro install ubuntu

# Access Ubuntu
proot-distro login ubuntu
```

---

## Configuration & Customization

### Shell Setup

#### Switch to Zsh
```bash
# Install Zsh
pkg install zsh

# Set as default shell
chsh -s zsh

# Create custom .zshrc
nano ~/.zshrc

# Add at the end
alias ll='ls -lah'
alias update='pkg update && pkg upgrade -y'
alias projects='cd ~/projects'
neofetch
```

#### Bash Customization
```bash
# Edit ~/.bashrc
nano ~/.bashrc

# Add aliases
alias py='python3'
alias nmap-quick='nmap -sV'
alias scan-local='arp-scan --localnet'

# Source the file
source ~/.bashrc
```

### SSH Setup

#### Generate Keys
```bash
# Generate SSH keys
ssh-keygen -t rsa -b 4096

# Output: ~/.ssh/id_rsa and ~/.ssh/id_rsa.pub
```

#### Start SSH Server
```bash
# Start sshd
sshd

# Check default port
# Termux SSH runs on port 8022

# Connect from another device
ssh -p 8022 user@<your-phone-ip>
```

#### Find Your IP
```bash
# Get IP address
ifconfig

# Or
ip addr show
```

---

## Practical Examples & Scripts

### Port Scanner Script

Create `port_scanner.py`:

```python
#!/usr/bin/env python3
"""
Simple Port Scanner
Scans common ports on a target host
"""

import socket
import sys

def scan_port(host, port):
    """Scan a single port"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((host, port))
        sock.close()
        return result == 0
    except socket.error as e:
        print(f"Error scanning {host}:{port}: {e}")
        return False

def main():
    """Main function"""
    # Define target
    host = input("Enter host to scan (e.g., google.com): ")
    
    # Common ports to scan
    ports = [
        21,    # FTP
        22,    # SSH
        80,    # HTTP
        443,   # HTTPS
        3306,  # MySQL
        5432,  # PostgreSQL
        5984,  # CouchDB
        6379,  # Redis
        8080,  # HTTP Alternative
        8443,  # HTTPS Alternative
    ]
    
    print(f"\n{'='*40}")
    print(f"Scanning {host}...")
    print(f"{'='*40}\n")
    
    open_ports = []
    
    for port in ports:
        if scan_port(host, port):
            print(f"[+] Port {port}: OPEN")
            open_ports.append(port)
        else:
            print(f"[-] Port {port}: CLOSED")
    
    print(f"\n{'='*40}")
    print(f"Open ports found: {len(open_ports)}")
    print(f"Ports: {open_ports}")
    print(f"{'='*40}\n")

if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\n[!] Scan interrupted by user")
        sys.exit(0)
```

**Usage:**
```bash
python3 port_scanner.py
```

### Network Enumeration Script

Create `network_enum.sh`:

```bash
#!/bin/bash
# Network Enumeration Script

echo "[*] Network Enumeration Tool"
echo "=============================="

# Get local network
echo -e "\n[*] Getting network information..."
ifconfig

# ARP scan
echo -e "\n[*] Scanning local network (ARP)..."
arp-scan --localnet 2>/dev/null || echo "arp-scan not available"

# DNS resolution
echo -e "\n[*] DNS test..."
nslookup google.com

# Traceroute
echo -e "\n[*] Traceroute to google.com..."
traceroute google.com | head -5

echo -e "\n[+] Enumeration complete!"
```

**Usage:**
```bash
chmod +x network_enum.sh
./network_enum.sh
```

### Security Audit Log

```bash
# Create audit directory
mkdir -p ~/security-audits

# Create audit log
cat > ~/security-audits/audit.log << 'EOF'
=== SECURITY AUDIT LOG ===
Date: $(date)

COMPLETED TASKS:
- [ ] TryHackMe "Introduction to Networking"
- [ ] TryHackMe "Nmap" Room
- [ ] Hack The Box - Easy Machines (5/5)
- [ ] PortSwigger - SQL Injection (Completed)

TOOLS PRACTICED:
- [ ] Nmap (basic scanning)
- [ ] Hydra (password testing)
- [ ] SQLmap (SQL injection)
- [ ] Burp Suite (web testing)

CERTIFICATIONS IN PROGRESS:
- CEH (50% complete)
- CompTIA Pentest+ (30% complete)

NOTES:
- Remember: Only test on authorized systems
- Document all activities
- Keep learning!
EOF

cat ~/security-audits/audit.log
```

### VPN Connection Script for HackTheBox/TryHackMe

Create `connect_vpn.sh`:

```bash
#!/bin/bash
# VPN Connection Script

echo "VPN Connection Manager"
echo "======================"
echo ""
echo "1. Connect to OpenVPN config"
echo "2. List available configs"
echo "3. Disconnect VPN"
echo ""

read -p "Choose option (1-3): " choice

case $choice in
    1)
        read -p "Enter path to VPN config file: " vpn_file
        if [ -f "$vpn_file" ]; then
            openvpn "$vpn_file"
        else
            echo "File not found!"
        fi
        ;;
    2)
        echo "Available VPN configs:"
        find ~/Downloads -name "*.ovpn" 2>/dev/null
        ;;
    3)
        echo "Disconnecting VPN..."
        pkill -f openvpn
        ;;
    *)
        echo "Invalid option"
        ;;
esac
```

---

## ALL-IN-ONE Installation

Copy and paste this complete script:

```bash
#!/bin/bash
# Complete Termux Setup Script

echo "[*] Starting Complete Termux Setup..."
echo "[*] This will take several minutes..."

# Update system
echo "[1/5] Updating system packages..."
pkg update && pkg upgrade -y

# Install repositories
echo "[2/5] Installing repositories..."
pkg install -y x11-repo

# Install all tools and languages
echo "[3/5] Installing programming languages..."
pkg install -y \
  python python-pip \
  nodejs \
  openjdk-17 \
  clang make \
  golang \
  rust \
  ruby

# Install security tools
echo "[4/5] Installing security tools..."
pkg install -y \
  nmap \
  netcat \
  sqlmap \
  hydra \
  hashcat \
  john \
  tcpdump \
  arp-scan \
  aircrack-ng \
  whois \
  traceroute \
  openssh

# Install utilities
echo "[5/5] Installing utilities..."
pkg install -y \
  git \
  wget \
  curl \
  zip \
  unzip \
  tar \
  nano \
  vim \
  build-essential \
  htop \
  tmux \
  mc \
  neofetch \
  figlet \
  cowsay \
  proot \
  zsh

# Upgrade Python packages
echo "[+] Upgrading Python packages..."
pip install --upgrade pip
pip install requests beautifulsoup4 paramiko flask django numpy pandas matplotlib opencv-python

# Setup Git
echo "[+] Configuring Git..."
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Create project directories
echo "[+] Creating project directories..."
mkdir -p ~/projects/{python,nodejs,go,rust}
mkdir -p ~/security-audits
mkdir -p ~/.ssh

# Done
echo ""
echo "=========================================="
echo "✓ Installation Complete!"
echo "=========================================="
echo ""
echo "Next steps:"
echo "1. Run: chsh -s zsh (to use Zsh)"
echo "2. Edit ~/.zshrc for customization"
echo "3. Start learning on TryHackMe/HackTheBox"
echo "4. Create your first project: cd ~/projects"
echo ""
```

**Usage:**
```bash
# Copy script
nano setup.sh

# Paste content above

# Make executable
chmod +x setup.sh

# Run it
./setup.sh
```

---

## Quick Reference

### Common Commands

| Command | Purpose |
|---------|---------|
| `pkg update && pkg upgrade` | Update all packages |
| `pkg install <package>` | Install a package |
| `pkg list-installed` | List installed packages |
| `pkg search <name>` | Search for packages |
| `pwd` | Show current directory |
| `ls -la` | List files detailed |
| `cd ~/` | Go to home |
| `mkdir <dir>` | Create directory |
| `nano <file>` | Edit file |
| `cat <file>` | View file contents |
| `chmod +x <file>` | Make executable |
| `./script.sh` | Run script |

### Python Quick Tips

```bash
# Virtual environment
python -m venv myenv
source myenv/bin/activate

# Run script
python3 script.py

# Install package
pip install package-name

# List packages
pip list
```

### Git Quick Tips

```bash
# Clone repository
git clone https://github.com/user/repo.git

# Create new repo
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <URL>
git push -u origin main

# Check status
git status

# View history
git log
```

### Nmap Quick Reference

```bash
# Basic scan
nmap target.com

# Scan specific port
nmap -p 80 target.com

# Scan all ports
nmap -p- target.com

# Service version detection
nmap -sV target.com

# OS detection
nmap -O target.com

# Aggressive scan
nmap -A target.com

# Save results
nmap -sV target.com -oN results.txt
```

### Learning Checklist

- [ ] Complete TryHackMe "Welcome" room
- [ ] Learn Nmap basics
- [ ] Practice port scanning (on authorized systems only)
- [ ] Set up GitHub account and first repo
- [ ] Create personal security audit log
- [ ] Join TryHackMe/HackTheBox
- [ ] Complete 5 beginner challenges
- [ ] Set up SSH keys for GitHub
- [ ] Create port scanner script
- [ ] Learn Python basics
- [ ] Practice with Burp Suite
- [ ] Start CEH/Pentest+ study
- [ ] Build security portfolio

---

## Important Reminders

### Legal & Ethical Guidelines

⚠️ **ALWAYS REMEMBER:**

1. **Authorization Required:** Only test systems you own or have explicit written permission to test
2. **Illegal Activities:** Unauthorized access, hacking, or testing is illegal in most jurisdictions
3. **Terms of Service:** Follow platform terms (TryHackMe, HackTheBox are legal sandboxes)
4. **Documentation:** Keep records of authorized testing
5. **Professional Ethics:** Maintain confidentiality of findings
6. **Responsible Disclosure:** Report vulnerabilities responsibly to organizations

### Security Best Practices

- Keep your tools and OS updated
- Use strong, unique passwords
- Enable 2FA on important accounts
- Never share credentials
- Don't run untrusted scripts
- Back up important files
- Use VPN when connecting to public WiFi

---

## Troubleshooting

### Storage Issues
```bash
# Check storage usage
df -h

# Clean package cache
pkg clean

# Remove unnecessary files
rm -rf ~/Downloads/*
```

### Permission Issues
```bash
# Make file executable
chmod +x script.sh

# View current permissions
ls -l script.sh
```

### Package Installation Issues
```bash
# Update again
pkg update

# Clear repository cache
pkg update --allow-insecure

# Install with verbose output
pkg install -y --verbose package-name
```

---

## Resources & Links

### Official Documentation
- Termux Wiki: https://wiki.termux.com/
- Termux Packages: https://packages.termux.dev/
- Termux GitHub: https://github.com/termux/termux-app

### Learning Platforms
- TryHackMe: https://tryhackme.com/
- Hack The Box: https://www.hackthebox.com/
- PortSwigger Academy: https://portswigger.net/web-security
- TCS/Cybrary: https://cybrary.it/

### Certifications
- EC-Council CEH: https://www.eccouncil.org/
- CompTIA Pentest+: https://www.comptia.org/
- Offensive Security OSCP: https://www.offensive-security.com/

### Tools Documentation
- Nmap: https://nmap.org/
- Metasploit: https://www.metasploit.com/
- Burp Suite: https://portswigger.net/burp
- OWASP ZAP: https://www.zaproxy.org/

---

## Summary

You now have a complete guide to:

✅ **Ethical Hacking Learning** - Platforms, tools, and certifications  
✅ **Termux Setup** - All languages and development tools installed  
✅ **Security Tools** - Network scanning, penetration testing, analysis  
✅ **Practical Scripts** - Ready-to-use security tools  
✅ **Best Practices** - Legal, ethical, and secure usage  

**Start your journey today:**
1. Download Termux from F-Droid
2. Run the all-in-one installation script
3. Join TryHackMe and complete your first room
4. Build your security skills ethically and legally

---

**Document Version:** 1.0  
**Last Updated:** June 27, 2024  
**Status:** Complete & Ready to Use

For questions or updates, refer to official documentation of respective tools and platforms.

---

*Remember: With great power comes great responsibility. Use these tools ethically and legally.*