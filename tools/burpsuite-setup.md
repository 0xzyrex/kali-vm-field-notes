# Burp Suite Proxy Not Intercepting Browser Traffic

## Problem

Burp Suite is open and running but the browser traffic is not being intercepted. The `Proxy → Intercept` tab is empty, or the browser shows:

```
Unable to connect
The proxy server is refusing connections
```

HTTPS sites may also show certificate errors even when Burp is configured.

---

## Environment

- Kali Linux VM (VirtualBox)
- Burp Suite Community Edition (pre-installed on Kali)
- Firefox ESR (Kali default browser)

---

## Root Cause

Burp Suite operates as a local MITM proxy. It sits between your browser and the internet, intercepting every request and response. For this to work, three things must all be true simultaneously:

1. **Burp must be listening** on a specific IP and port (`127.0.0.1:8080`)
2. **Firefox must be configured** to send all traffic to that address
3. **Burp's CA certificate must be trusted** by Firefox — otherwise HTTPS connections fail because Firefox detects an unexpected certificate (Burp's self-signed one)

Any one of these missing = broken interception.

---

## Diagnosis

```bash
# Check if Burp is actually listening on 8080
ss -tulnp | grep 8080
# Should show: LISTEN  0  50  127.0.0.1:8080

# Confirm from Firefox's perspective
# Navigate to: http://127.0.0.1:8080
# If Burp is running, you'll see the Burp welcome page
```

Inside Burp Suite:
```
Proxy → Options → Proxy Listeners
# Confirm: Running ✅ | Interface: 127.0.0.1:8080
```

---

## Full Setup — Step by Step

### Step 1 — Launch Burp Suite

```bash
# From terminal (run in background)
burpsuite &

# Or from Kali menu:
# Applications → Web Application Analysis → burpsuite
```

Accept the default temporary project and default settings on startup.

### Step 2 — Verify Proxy Listener

Inside Burp Suite:

```
Proxy → Options → Proxy Listeners
```

Confirm there is an active entry:

```
Running: ✅    Interface: 127.0.0.1:8080
```

If missing — click **Add**:
```
Bind to port: 8080
Bind to address: Loopback only (127.0.0.1)
```

### Step 3 — Configure Firefox Proxy

```
Firefox → Settings → search "proxy" → Settings...
→ Manual proxy configuration

HTTP Proxy:   127.0.0.1     Port: 8080
              ☑ Use this proxy server for all protocols
```

Click **OK**.

### Step 4 — Install Burp CA Certificate

With Burp running and Firefox proxy set:

1. Open Firefox → navigate to `http://burpsuite` or `http://127.0.0.1:8080`
2. Click **CA Certificate** → download `cacert.der`
3. Firefox → **Settings → Privacy & Security → View Certificates**
4. **Authorities tab → Import** → select the downloaded `cacert.der`
5. Check: ✅ **Trust this CA to identify websites**
6. Click OK → restart Firefox

### Step 5 — Confirm Interception Works

In Burp Suite:
```
Proxy → Intercept → (button shows "Intercept is on")
```

In Firefox: visit any site. Burp should catch and hold the request. Click **Forward** to pass it through.

---

## Routing Python Scripts Through Burp

```python
import requests
import urllib3

urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

proxies = {
    "http":  "http://127.0.0.1:8080",
    "https": "http://127.0.0.1:8080"
}

response = requests.post(
    "https://target.web-security-academy.net/login",
    data={"username": "admin", "password": "test"},
    proxies=proxies,
    verify=False
)

print(response.status_code)
print(response.text[:500])
```

---

## Quick Checklist

| Step | Location in Burp |
|---|---|
| Burp listener active on 127.0.0.1:8080 | Proxy → Options → Proxy Listeners |
| Firefox proxy set to 127.0.0.1:8080 | Firefox Settings → Network Settings |
| Burp CA cert installed in Firefox | Firefox → Certificates → Authorities |
| Intercept is ON | Proxy → Intercept tab |

---

## Toggle Intercept Without Losing History

When you want to browse without stopping at every request:

```
Proxy → Intercept → click to toggle "Intercept is off"
```

Burp continues logging all traffic in **Proxy → HTTP history** even when intercept is off. This is useful for passive reconnaissance — let the app load fully, then review everything that was sent.

---

## Technical Security Analysis

What you just configured manually — pointing a browser at a proxy that presents its own certificate — is structurally identical to what attackers deploy in corporate network MITM attacks, what state-level actors use to surveil national internet traffic, and what some commercial "security" products do to inspect employee HTTPS traffic.

The mechanism that makes it possible is CA certificate trust. Your browser ships with a list of trusted Certificate Authorities. When you visit `https://google.com`, your browser verifies that Google's certificate is signed by one of those trusted CAs. Burp is not a trusted CA by default — which is why you get certificate errors before installing `cacert.der`. The moment you install it and mark it trusted, you have told Firefox: "this entity is allowed to sign certificates for any domain." Burp then generates a certificate on-the-fly for every HTTPS site you visit, signs it with its own CA, and your browser accepts it without complaint.

This is exactly the attack surface that **rogue CA certificate installation** targets. Malware that installs a CA certificate into the Windows or Firefox certificate store can perform transparent HTTPS interception of every site the victim visits. In corporate environments, attackers who gain Active Directory access can push a rogue CA certificate via Group Policy to all domain-joined machines simultaneously — silently enabling MITM interception of the entire company's HTTPS traffic. This is also how some nation-state surveillance programs have operated: by compromising or coercing local CAs to issue fraudulent certificates, or by issuing them from state-controlled CAs pre-trusted in browsers.

The practical takeaway: a CA certificate is not just a technical configuration item — it is a position of complete trust in the encryption chain. On your pentest VM, it is a tool. On a machine you use for banking or sensitive communications, audit your trusted CA store periodically. Any entry you do not recognize warrants investigation.

---

## Status

✅ Confirmed working — Burp Suite Community, Firefox ESR, Kali Linux VM — August 2026
