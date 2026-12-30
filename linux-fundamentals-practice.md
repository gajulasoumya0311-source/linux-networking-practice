# Linux Fundamentals and Remote Access Practice

## Learning Resource
TechITFactory - 100 Days of DevOps

## 1. Linux User Management

Commands practiced:

- `sudo adduser pranav`
- `sudo adduser rekha`
	- `sudo passwd jethalal`
- `cat /etc/passwd`
- `whoami`
- `sudo su rekha`

### What I Learned
- How to create Linux users.
- How to manage user passwords.
- How to check available users.
- How to switch between users.

## 2. Linux Directory Navigation

Commands practiced:

- `ls -l`
- `ls /`
- `cd /usr/bin`
- `cd /var/log`
- `ls -l | tail -n 10`

### What I Learned
- Navigating Linux directories.
- Understanding important system directories.
- Viewing files and logs.

## 3. System Monitoring

Commands practiced:

- `hostname -I`
- `top`

### What I Learned
- Checking system IP addresses.
- Monitoring running processes.

## 4. Linux Documentation

Commands practiced:

- `man man`
- `whoami --version`
- `history`

### What I Learned
- Reading Linux command manuals.
- Checking command versions.
- Reviewing command history.

## 5. Vim Editor

Command practiced:

- `vim jenkins`

### What I Learned
- Opening files in Vim.
- Navigating the editor.
- Exiting Vim.

## 6. Remote Desktop Protocol (RDP)

### Environment
- Ubuntu Server 24.04 LTS
- Oracle VirtualBox
- Windows Remote Desktop Connection

### Problem
Initially, I was unable to connect to my Ubuntu VM using RDP.

### Troubleshooting

Checked whether port 3389 was listening:

`sudo ss -tlnp | grep 3389`

Checked XRDP service:

`systemctl status xrdp --no-pager`

Initially, XRDP service was unavailable.

### Concepts Learned

- RDP provides graphical remote access.
- SSH provides remote command-line access.
- SSH commonly uses port 22.
- RDP commonly uses port 3389.
- Ubuntu Server may require a desktop environment for GUI access.

### Learning Outcome
Explored remote access configuration and troubleshooting
on an Ubuntu virtual machine.

## 7. Key Takeaways

- Linux user management is important for DevOps.
- System monitoring helps troubleshoot servers.
- Linux logs help investigate issues.
- SSH and RDP serve different remote access needs.
- Practical troubleshooting improves Linux administration skills.


# 8. Linux File System Hierarchy (FHS)

### Topics Studied
- Linux File System Hierarchy
- Standard Linux directories
- Purpose of important system directories
- Linux Foundation and FHS basics

### Important Directories

| Directory | Purpose |
|-----------|---------|
| `/` | Root of the filesystem |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/etc` | System configuration files |
| `/home` | User home directories |
| `/root` | Root user's home directory |
| `/usr` | User applications and utilities |
| `/var` | Variable data such as logs |
| `/tmp` | Temporary files |
| `/boot` | Boot-related files |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/sys` | Kernel and device information |

### Hands-on Practice

Commands practiced:

- `ls /`
- `ls -l /`
- `cd /usr/bin`
- `ls -l`
- `cd /var/log`
- `ls -l | tail -n 10`

### What I Learned

- Linux follows a hierarchical directory structure.
- The root directory `/` is the starting point.
- `/etc` contains system configuration files.
- `/var/log` contains system and application logs.
- `/usr/bin` contains executable programs.
- Understanding directories helps with server administration.
## Git Troubleshooting Practice

### Problem
My GitHub commits were visible in the repository,
but they were not appearing on my contribution graph.

### Investigation
Checked the commit author email using:

`git log -3 --format="%h %an <%ae>"`

Found that recent commits used a different email
from my GitHub-associated email.

### Solution for Future Commits
Configured the correct Git email:

`git config user.email "gajulasoumya0311@gmail.com"`

### What I Learned
- Git commits store author information.
- Changing Git email does not update old commits.
- `git push` does not create a new commit.
- GitHub contributions depend on commit attribution.
