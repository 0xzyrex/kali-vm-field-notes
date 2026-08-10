# HackerOne — Account Setup, Hacker101 & First Bug Bounty Steps

## Purpose

This writeup covers the full HackerOne onboarding process — account creation, 2FA hardening, Hacker101 CTF registration, choosing your first program, and structuring your workflow for your first valid report.

---

## Environment

- Kali Linux VM (VirtualBox) — primary hacking machine
- Burp Suite Community Edition — traffic interception
- Firefox ESR — target browsing
- HackerOne account: [your handle]
- Hacker101: linked to HackerOne account

---

## Step 1 — Create Your HackerOne Account

```
https://hackerone.com/users/sign_up
```

Fill in:
- **Username** — this is your public hacker identity. Choose it carefully. It appears on your profile, Hall of Fame entries, and reports. Make it consistent with your other handles.
- **Email** — use a dedicated security email, not your personal one
- **Password** — use a password manager, generate 20+ character random password

---

## Step 2 — Enable 2FA (Do This Immediately)

HackerOne accounts are high-value targets. Attackers who compromise a researcher's account can access private program invitations, disclosed report history, and unpublished vulnerabilities.

```
Profile → Settings → Authentication → Two-factor authentication → Enable
```

**Use an authenticator app — not SMS:**

Recommended apps:
- **Aegis** (Android, open source, offline) — best choice
- **Google Authenticator** (simple, works)
- **Authy** (cross-device but cloud-synced — lower security)

Process:
1. HackerOne shows a QR code
2. Open your authenticator app → scan QR code
3. Enter the 6-digit code to confirm setup
4. **Save your backup codes** — store them offline, not in the cloud

```bash
# Store backup codes safely on Kali
mkdir -p ~/secure/h1
nano ~/secure/h1/backup-codes.txt
chmod 600 ~/secure/h1/backup-codes.txt
```

---

## Step 3 — Complete Your Profile

A complete profile matters. Program managers review researcher profiles before granting private invitations.

```
Profile → Edit Profile
```

Fill in:
- **Bio** — brief, professional. Mention your focus areas (web, mobile, etc.)
- **Website** — your GitHub profile or Hashnode blog
- **Location** — optional but builds trust
- **Skills** — select your actual competency areas

Link your accounts:
```
Profile → Settings → Connected Accounts
→ Link GitHub
```

---

## Step 4 — Register on Hacker101 and Link to HackerOne

Hacker101 is HackerOne's free training platform. Completing CTF challenges earns points that unlock **private program invitations** — the best programs are private.

```
https://www.hacker101.com
```

1. Sign up at `hacker101.com` using the **same email** as your HackerOne account
2. Link accounts:
   ```
   Hacker101 → Settings → Link HackerOne Account
   ```
3. Confirm the link in your HackerOne notifications

**First CTF challenge to complete:**
```
Hacker101 CTF → Micro-CMS v1 (Easy)
```
This is the recommended entry point — it covers XSS and basic web vulnerabilities in a safe environment.

---

## Step 5 — Understand the Program Types

| Type | Description | Best For |
|---|---|---|
| **Public programs** | Open to all hackers | Beginners — no invitation needed |
| **Private programs** | Invitation only | Earned via Hacker101 points + reputation |
| **VDP (Vulnerability Disclosure)** | No monetary reward — acknowledgement only | Safe starting point, no pressure |
| **Bug Bounty** | Paid rewards per valid report | When you have confirmed skills |

**Recommended starting path:**
```
Hacker101 CTF → VDP programs → Small paid public programs → Private programs
```

---

## Step 6 — Choose Your First Program

Go to:
```
https://hackerone.com/opportunities/all/search
```

Filter by:
- **Managed by HackerOne** — better triage quality
- **Response efficiency** — programs that actually respond
- **Asset type: Web** — stick to web for now

**What to look for in scope:**
```
In scope:
  *.example.com          ← wildcard = large attack surface
  api.example.com        ← API endpoints are goldmines
  app.example.com        ← main application

Out of scope:
  blog.example.com       ← skip these
  *.staging.example.com  ← never test staging without explicit permission
```

---

## Step 7 — Your Highest-Probability First Bug: IDOR

IDOR (Insecure Direct Object Reference) is the highest-probability path to a first valid report for a new researcher.

**What it looks like:**

```
# You are logged in as user A
# Your profile URL is:
https://app.example.com/users/1042/profile

# Change the ID to another user's ID
https://app.example.com/users/1043/profile

# If you can see or modify user 1043's data → IDOR
```

**Where to look:**
- Profile edit endpoints
- Order history / invoice downloads
- File upload/download with numeric IDs
- Password reset flows
- API endpoints: `GET /api/v1/users/{id}`

**Tools for finding IDOR:**
```bash
# Burp Suite Intruder — enumerate IDs
# Set the numeric ID as a payload position
# Fuzz with a range: 1000–1100
# Look for 200 responses when you should get 403
```

---

## Step 8 — Report Writing Format

A clear report is the difference between a valid finding and a duplicate or informative. Use this structure:

```markdown
**Title:** IDOR in /api/v1/users/{id} allows access to other users' PII

**Severity:** High

**Description:**
An authenticated user can access another user's private profile data
by modifying the numeric user ID in the API endpoint.

**Steps to Reproduce:**
1. Log in as User A (user_id: 1042)
2. Send the following request in Burp Suite:
   GET /api/v1/users/1043/profile
   Authorization: Bearer <User_A_token>
3. Observe the response contains User B's name, email, and address

**Impact:**
Any authenticated user can enumerate and access the personal data
of all other users on the platform, constituting a full PII exposure.

**Proof of Concept:**
[Attach Burp Suite screenshot of request/response]

**Remediation:**
Implement server-side authorization checks that verify the requesting
user's ID matches the requested resource's owner ID before returning data.
```

---

## Burp Suite Setup for Bug Bounty

```bash
# Launch Burp before opening the target
burpsuite &

# In Firefox:
# Set proxy to 127.0.0.1:8080
# Ensure Burp CA cert is installed

# In Burp — set scope to only intercept the target
# Proxy → Options → Intercept Client Requests
# → check "and URL is in target scope"

# Add target scope:
# Target → Scope → Add → https://app.example.com
```

This prevents Burp from filling up with irrelevant traffic.

---

## Workflow for Each Target Session

```bash
# 1. Open Burp Suite
burpsuite &

# 2. Take baseline screenshots before touching anything
flameshot gui

# 3. Browse the application normally — understand it first
# 4. Map endpoints in Burp → Target → Site Map
# 5. Start testing specific features methodically
# 6. Document every interesting request
# 7. Screenshot every step of a potential finding

# Notes go here:
nano ~/writeups/bugbounty/notes/target-name-$(date +%Y-%m-%d).md
```

---

## Points Needed for Private Invitations (Hacker101)

| Points | Reward |
|---|---|
| 26 pts | First private invitation |
| 50 pts | More invitations |
| 100+ pts | Premium programs |

Each Hacker101 CTF flag = points. Complete CTF challenges to unlock private programs without needing a public track record first.

---

## Technical Security Analysis

Bug bounty platforms are, at their core, a formalization of the tension between two historically opposed groups — software vendors who wanted vulnerability research suppressed, and security researchers who believed publishing findings protected the public.

Before coordinated disclosure frameworks existed, the options were binary: report privately and risk being ignored or legally threatened, or publish fully and risk being prosecuted under the Computer Fraud and Abuse Act regardless of intent. Researchers like Rain Forest Puppy (RFP) formalized the concept of Responsible Disclosure in the early 2000s — a defined window of time to fix a vulnerability before public release. HackerOne, Bugcrowd, and similar platforms operationalized this relationship at scale, adding legal safe harbor language, standardized triage, and financial incentive.

The legal layer matters more than most new researchers realize. When you register on HackerOne and test a program, you are operating under that program's specific policy — which grants you limited, conditional authorization to test defined assets. The moment you test out-of-scope assets, you lose that authorization and revert to being an unauthorized actor under the CFAA and its international equivalents. The program policy is not a formality. Read it every time, for every target, before you send a single request.

There is also a subtler risk: the report you write becomes a record. If you report a vulnerability and then that same vulnerability is later exploited by a third party before the patch ships, your report exists as evidence of when it was known. On responsible disclosure timelines, this has occasionally led to researchers being subpoenaed in legal proceedings. The practical implication: write reports with precision, avoid speculative or inflammatory language about impact, and never discuss unsubmitted findings publicly — not on X, not on Discord, not even privately in DMs that could be screenshotted.

The positive version of this same principle is what makes a strong public portfolio: every valid report you submit, every CVE you get credited on, every Hall of Fame listing is a verifiable, timestamped proof-of-work that no certificate or degree can replicate. Your HackerOne reputation is a cryptographic signature on your capability. Build it carefully.

---

## Status

✅ Account created — 2FA enabled — Hacker101 linked — August 2026

**Next action:** Complete Hacker101 CTF → Micro-CMS v1 (first flag)
