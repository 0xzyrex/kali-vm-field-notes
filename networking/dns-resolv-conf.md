# DNS Resolution Failing — No Internet in Kali VM

## Problem

Kali VM has no internet or DNS fails after reboot. Symptoms:

```bash
ping google.com
# ping: google.com: Temporary failure in name resolution

curl https://google.com
# curl: (6) Could not resolve host: google.com

sudo apt update
# Err:1 http://kali.download/kali kali-rolling InRelease
# Temporary failure resolving 'kali.download'
```

But pinging by raw IP works:

```bash
ping 8.8.8.8
# PING 8.8.8.8: 56 data bytes — this works
```

IP connectivity is fine. DNS specifically is broken.

---

## Environment

- Kali Linux VM (VirtualBox)
- Network adapter: NAT or Bridged
- Host: Windows 11

---

## Root Cause

`/etc/resolv.conf` is the file Linux checks first when it needs to resolve a domain name to an IP address. It contains one or more `nameserver` entries pointing to DNS servers.

Two things break it in a VM:

1. **The file is empty or contains wrong/unreachable nameservers** — common when VirtualBox's internal DHCP pushes a private address that doesn't do DNS
2. **NetworkManager or systemd-resolved overwrites the file on every reboot** — your manual fix disappears silently after restart

---

## Diagnosis

```bash
# View current DNS config
cat /etc/resolv.conf
# Bad: empty file, or only 127.0.0.53 with no working fallback
# Good: contains nameserver 8.8.8.8 or similar public DNS

# Test DNS resolution directly
nslookup google.com
resolvectl status

# Check if resolv.conf is a symlink (managed externally)
ls -la /etc/resolv.conf
# Symlink → controlled by systemd-resolved, will be overwritten

# Check if the file is already immutable
lsattr /etc/resolv.conf
# ----i--- = immutable flag set (good if already fixed)
# --------- = mutable (gets overwritten on reboot)
```

---

## Fix

**Fix 1 — Write correct nameservers**
```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "nameserver 8.8.4.4" >> /etc/resolv.conf
echo "nameserver 1.1.1.1" >> /etc/resolv.conf
```

Test immediately:
```bash
ping -c 3 google.com
```

**Fix 2 — Lock the file so nothing can overwrite it**
```bash
sudo chattr +i /etc/resolv.conf
```

`chattr +i` sets the **immutable bit** at the filesystem level — even root cannot modify, delete, or overwrite this file until the flag is removed. This is below NetworkManager and systemd-resolved — they cannot bypass it.

Verify it is locked:
```bash
lsattr /etc/resolv.conf
# Should show: ----i---------e------- /etc/resolv.conf
```

To unlock later for editing:
```bash
sudo chattr -i /etc/resolv.conf
```

---

## Complete Fix (Copy-Paste Ready)

```bash
# Step 1: Unlock in case already locked from a previous attempt
sudo chattr -i /etc/resolv.conf 2>/dev/null || true

# Step 2: Write clean, reliable nameservers
sudo bash -c 'cat > /etc/resolv.conf << EOF
nameserver 8.8.8.8
nameserver 8.8.4.4
nameserver 1.1.1.1
EOF'

# Step 3: Lock it permanently against overwrites
sudo chattr +i /etc/resolv.conf

# Step 4: Verify resolution works
ping -c 3 google.com
nslookup google.com
```

---

## Why These Nameservers

| Server | Provider | Notes |
|---|---|---|
| 8.8.8.8 | Google DNS | Fast, global, highly reliable |
| 8.8.4.4 | Google DNS | Secondary — fallback |
| 1.1.1.1 | Cloudflare | Privacy-focused, fastest worldwide |

---

## Technical Security Analysis

DNS is among the most underestimated attack surfaces in a network. Every domain lookup your machine makes passes through whatever nameserver is in `/etc/resolv.conf` — and that server sees every hostname you query, whether you are visiting a site, pulling a package, or reaching a C2 beacon.

Attackers who gain a foothold on a Linux system routinely replace `/etc/resolv.conf` entries with a server they control. From that point, every DNS query the machine makes can be intercepted, logged, and selectively poisoned — returning fake IPs for update servers, security tools, or internal hostnames. This is one of the most elegant persistence and lateral movement techniques available because it is invisible to process monitoring: no new process is spawned, no binary is dropped, no cron job is created. The file simply points to the wrong nameserver.

Conversely, `chattr +i` is itself a technique used by rootkits and malware for the same reason — to lock their own files, configurations, or backdoors against removal. On an incident response engagement, finding immutable files (`lsattr -R / 2>/dev/null | grep '\-\-\-\-i'`) is a standard persistence hunting step. If you ever do IR work, run that command early. A legitimate system rarely has immutable files outside of `/boot`. A rootkitted system often does.

The dual nature of `chattr +i` is a good example of why there are no inherently defensive or offensive tools — only context. The same attribute that protects your DNS config is the same one that hides a webshell from `rm`.

---

## Status

✅ Confirmed working — Kali Linux VM, VirtualBox, Windows 11 host — fix persists across reboots — August 2026
