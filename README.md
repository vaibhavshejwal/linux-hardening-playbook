# Linux Hardening Playbook

## Problem Statement
Within hours of launching a fresh EC2 instance, automated bots from 
public IPs were already attempting unauthorized access such as trying common 
usernames like `admin` and `orangepi` against the default SSH port 22. 
This is not a theoretical risk, this was captured in auth.log and it 
happens to every public server by default.

A default Ubuntu server ships with no firewall, root login enabled, 
password authentication allowed, and SSH on port 22 which is the most scanned 
port on the internet. This project hardens all three attack surfaces: 
user management, SSH configuration, and network exposure.

## Three Pillars of Linux Hardening
```
1. User Management    — least privilege, no root access
2. SSH Hardening      — lock down the front door
3. Network Exposure   — control exactly what reaches the server
```

## What We Changed

| Setting | Before | After |
|---|---|---|
| SSH Port | 22 (default, scanned by bots) | 2222 |
| Root Login | Enabled | Disabled |
| Password Auth | Enabled | Disabled (key only) |
| MaxAuthTries | Unlimited | 3 |
| Firewall | Inactive | UFW active, default deny |
| Default User | ubuntu/root | devops (least privilege) |

## Architecture
```
Internet
    │
    │  Port 2222 only (SSH)
    │  Port 80 only (HTTP)
    │  Everything else → BLOCKED by UFW
    ▼
AWS EC2 (Ubuntu 22.04)
    │
    ├── UFW Firewall (default deny incoming)
    ├── SSH on port 2222 (key auth only)
    └── devops user (sudo, no root login)
```

## Setup Steps

### 1. Create dedicated user
```bash
sudo adduser devops
sudo usermod -aG sudo devops
sudo mkdir -p /home/devops/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/devops/.ssh/
sudo chown -R devops:devops /home/devops/.ssh
sudo chmod 700 /home/devops/.ssh
sudo chmod 600 /home/devops/.ssh/authorized_keys
```

### 2. Harden SSH config
```bash
sudo nano /etc/ssh/sshd_config
```
Set these values:
```
Port 2222
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
```

### 3. Configure firewall
```bash
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw enable
sudo systemctl restart sshd
```

### 4. Verify
```bash
# Check firewall status
sudo ufw status verbose

# Check for bot attempts (should stop after port change)
sudo grep "Invalid user" /var/log/auth.log | tail -20
```

## Evidence — Attacks Before Hardening
```
Mar 18 17:40:29 sshd: Invalid user admin from 14.194.19.30
Mar 18 17:41:09 sshd: Invalid user orangepi from 14.194.19.30
```
Attacks stopped immediately after changing SSH port and enabling UFW.

## What I Learned
- Every public server gets scanned — security is not optional
- Default deny firewall is more powerful than trying to block specific threats
- SSH port change eliminates automated bot noise immediately
- Permissions on SSH keys must be exact — SSH refuses loose permissions
- Always verify a new user works before locking out the old one
- Never touch SSH config without a backup access method (AWS Session Manager)

## Custom Features
- Evidence-based hardening — attacks captured in auth.log before and after
- MaxAuthTries 3 — brute force protection beyond default config
- Dedicated devops user replacing default ubuntu user
