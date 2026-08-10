# Kali & Metasploitable VMs Can't Reach Each Other

## Problem

Two VMs running in VirtualBox — Kali Linux (attacker) and Metasploitable 2 (target) — cannot communicate:

```bash
# From Kali
ping 192.168.x.x
# Request timeout for icmp_seq 0
# Destination Host Unreachable
```

Both VMs are running. Both show network adapters active. They still cannot see each other.

---

## Environment

- Kali Linux VM — attacker machine
- Metasploitable 2 VM — intentionally vulnerable target
- Hypervisor: VirtualBox on Windows 11
- Goal: Internal pentest lab for MITM, exploitation, ARP spoofing practice

---

## Root Cause

Three independent causes — any one of them blocks communication:

**Cause 1 — Subnet mismatch**
VMs end up on different IP ranges. Kali might be on `10.0.2.15/24` (NAT range) and Metasploitable on `192.168.56.101/24` (Host-Only range). Different subnets cannot directly communicate without a router.

**Cause 2 — Wrong adapter type**
NAT adapters give each VM internet access but completely isolate VMs from each other. They are designed this way — NAT creates a private bubble per VM.

**Cause 3 — Promiscuous mode disabled**
VirtualBox blocks promiscuous mode by default. Without it, the virtual NIC drops all packets not addressed to its own MAC — making ARP spoofing and packet sniffing with Wireshark produce empty captures.

---

## Diagnosis

```bash
# On Kali — check IP address and which subnet you're on
ip addr show
ip route show

# On Metasploitable — check its IP
# Login credentials: msfadmin / msfadmin
ifconfig

# Try reaching the VirtualBox Host-Only gateway (if configured)
ping 192.168.56.1

# Check VirtualBox adapter settings for each VM:
# VM Settings → Network → Attached to: (what type?)
```

---

## Fix

### Step 1 — Change Both VMs to Host-Only Adapter

In VirtualBox GUI — do this for **each VM**:

```
VM Settings → Network → Adapter 1
  Attached to: Host-Only Adapter
  Name: VirtualBox Host-Only Ethernet Adapter
```

> Host-Only creates a private LAN between the host machine and all VMs on that adapter. VMs can reach each other and the host but not the internet.

**If you need both internet AND lab access** (recommended):

```
Adapter 1: NAT          ← internet access for tools and updates
Adapter 2: Host-Only    ← VM-to-VM lab communication
```

### Step 2 — Assign Static IPs

This prevents DHCP from assigning mismatched addresses on reboot.

**On Kali:**
```bash
# Find your interface name
ip addr show
# Look for eth0, eth1, or enp0s3 — whichever is your Host-Only adapter

# Assign static IP temporarily to test
sudo ip addr add 192.168.56.10/24 dev eth0
sudo ip link set eth0 up

# Make it permanent
sudo nano /etc/network/interfaces
```

Add these lines:
```
auto eth0
iface eth0 inet static
  address 192.168.56.10
  netmask 255.255.255.0
  gateway 192.168.56.1
```

**On Metasploitable:**
```bash
sudo nano /etc/network/interfaces
```

Add:
```
auto eth0
iface eth0 inet static
  address 192.168.56.20
  netmask 255.255.255.0
  gateway 192.168.56.1
```

Restart networking on both VMs:
```bash
sudo systemctl restart networking
# or on older systems:
sudo /etc/init.d/networking restart
```

### Step 3 — Enable Promiscuous Mode for Sniffing

In VirtualBox GUI — for **each VM**:

```
VM Settings → Network → Adapter 1 → Advanced
  Promiscuous Mode: Allow All
```

Without this, your ARP spoofing and Wireshark captures will be empty — VirtualBox silently drops packets not addressed to the VM's own MAC.

---

## Verify Everything Works

```bash
# Ping Metasploitable from Kali
ping 192.168.56.20

# Run nmap against the target
nmap -sV 192.168.56.20

# Confirm promiscuous mode is active
ip link show eth0
# Flags should include PROMISC:
# <BROADCAST,MULTICAST,PROMISC,UP,LOWER_UP>
```

---

## VirtualBox Adapter Quick Reference

| Adapter Type | Internet | VM↔VM | VM↔Host | Recommended For |
|---|---|---|---|---|
| NAT | ✅ | ❌ | ❌ | Internet only |
| Bridged | ✅ | ✅ | ✅ | Realistic network simulation |
| Host-Only | ❌ | ✅ | ✅ | Isolated pentest lab |
| Internal | ❌ | ✅ | ❌ | Air-gapped lab |

**Best lab config:** Adapter 1 = NAT, Adapter 2 = Host-Only

---

## Technical Security Analysis

The lab setup you just built is a faithful miniature of the network segment architecture that penetration testers encounter on real engagements — and enabling promiscuous mode is precisely what makes it realistic.

In a real switched network, your NIC only receives frames addressed to its own MAC. Promiscuous mode disables that filter and accepts all frames the physical layer can see. On a hub (rare now) this means everything. On a switch, this means only broadcast traffic and frames destined for your port — unless you pair it with ARP spoofing.

ARP spoofing exploits the stateless, trust-everything design of the Address Resolution Protocol. Because ARP has no authentication mechanism, any host on a LAN can broadcast a gratuitous ARP reply claiming to own any IP — including the default gateway's IP. Victims update their ARP cache and start sending all their traffic to the attacker. This is not a vulnerability in the classic sense — it is the protocol working as designed, in an environment it was not designed for.

The practical consequence in real engagements: once you establish a MITM position via ARP spoofing, you can read all unencrypted traffic (HTTP, FTP, Telnet, SMTP without STARTTLS) in cleartext, and you can perform SSL stripping against HTTPS if HSTS is not enforced. You can also inject TCP payloads — serving malicious JavaScript into HTTP responses or replacing downloaded executables with backdoored versions mid-stream. This is called a MITM content injection attack, and it was the technique behind the Lenovo Superfish incident and the NSA's QUANTUM INSERT program.

The subnet misconfiguration you fixed — two VMs on different ranges — is also an intentional security control in production environments. Network segmentation via VLANs is specifically designed to prevent an attacker who compromises one segment from directly reaching another. A compromised web server in a DMZ should not be able to directly ARP spoof the internal finance VLAN. Understanding why your VMs couldn't talk is understanding why segmentation works.

---

## Status

✅ Confirmed working — Kali + Metasploitable 2, VirtualBox, Windows 11 host — August 2026
