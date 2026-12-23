# linux-networking-practice
My hands-on Linux networking practice for DevOps learning.
# Linux Networking Practice

## About This Repository

I am learning Linux networking as part of my
DevOps learning journey.

This repository contains networking commands
that I practiced on my Ubuntu Linux server.

## Environment

- Operating System: Ubuntu 24.04
- Hostname: jenkins
- Shell: Bash

## Commands Practiced

### 1. Check Network Interfaces

```bash
ip addr
```

**Purpose:**

Displays network interfaces and IP addresses.

**What I Learned:**

- `lo` is the loopback interface.
- `enp0s3` is my Ethernet interface.
- `UP` indicates that an interface is enabled.

### 2. Check Routing Table

```bash
ip route
```

**Purpose:**

Displays the routing table and default gateway.

**What I Learned:**

- A default gateway helps reach other networks.
- Linux uses routing information to send packets.

### 3. Test Network Connectivity

```bash
ping -c 4 8.8.8.8
```

**Purpose:**

Tests connectivity to an external IP address.

**My Result:**

- 4 packets transmitted
- 4 packets received
- 0% packet loss

### 4. Check DNS Resolution

```bash
dig google.com
```

**Purpose:**

Queries DNS records for a domain.

**What I Learned:**

DNS helps translate domain names into IP addresses.

### 5. Check DNS Configuration

```bash
resolvectl status
```

**Purpose:**

Displays configured DNS servers.

### 6. Check Listening Ports

```bash
ss -tulnp
```

**Purpose:**

Displays listening TCP and UDP sockets.

**Observation:**

During my practice, I identified ports
22, 80, and 8080 in the listening state.

### 7. Check IPv4 and IPv6

```bash
ping -4 -c 4 google.com
```

```bash
ping -6 -c 4 google.com
```

**Purpose:**

Tests IPv4 and IPv6 connectivity.

**My Result:**

Both tests completed with 0% packet loss.

## Key Learnings

Through this practice, I learned:

- What a network interface is
- The difference between localhost and a network IP
- What a default gateway does
- How Linux routing works
- How to test network connectivity
- How DNS resolution works
- How to inspect listening ports

## Future Learning

I plan to expand this repository with:

- HTTP troubleshooting using curl
- SSH basics
- Additional Linux networking commands
