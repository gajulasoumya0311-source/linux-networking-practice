# Linux and DevOps Troubleshooting Practice

## 1. IPv4 vs IPv6 Connectivity

**Problem:** `ping google.com` showed 100% packet loss.

**Commands Used:**
- `ping -4 -c 4 google.com`
- `ping -6 -c 4 google.com`
- `ip -6 addr`
- `ip -6 route`
- `curl -4 -I https://google.com`
- `curl -6 -I https://google.com`

**Findings:**
- IPv4 connectivity was working.
- IPv6 address and default route were configured.
- Local IPv6 gateway was reachable.
- External IPv6 HTTPS connections timed out.

**Status:** Root cause not confirmed.

**Learning:** IPv4 and IPv6 connectivity should be tested separately.

## 2. Linux File Ownership

**Problem:** `chown` returned "Operation not permitted".

**Solution:**
- Used `sudo chown soumya:jenkins app.log`.
- Used `sudo chgrp devops app.log`.
- Verified ownership using `ls -l`.

**Result:** File owner changed to `soumya` and group to `devops`.

**Status:** Resolved.

## 3. Invalid User and Group

**Problem:** `chown` returned invalid user/group errors.

**Commands Learned:**
- `id username`
- `getent group groupname`
- `sudo adduser username`
- `sudo groupadd groupname`

**Learning:** Users and groups must exist before assigning file ownership.

## 4. Jenkins Agent SSH Failure

**Problem:** Jenkins logs showed SSH launch failures for node1 and node2.

**Commands Used:**
- `journalctl -u jenkins -n 10`
- `nc -zvw 3 192.168.1.4 22`

**Result:** TCP connection to port 22 timed out.

**Status:** Root cause not confirmed.

**Learning:** Check service logs and network connectivity when troubleshooting Jenkins agents.

## 5. HTTP and Port Troubleshooting

**Commands Used:**
- `ss -tulnp`
- `curl -I http://localhost:8080`
- `curl -I http://localhost:80`

**Findings:**
- Jenkins was listening on port 8080.
- Jenkins returned HTTP 403.
- Nginx was listening on port 80.
- Nginx returned HTTP 200.

**Learning:** A listening port does not guarantee a successful application response.

