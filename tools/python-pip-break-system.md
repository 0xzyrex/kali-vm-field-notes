# pip Install Fails — "Externally Managed Environment"

## Problem

Running `pip install` on Kali returns:

```
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, the installer has been
    disabled for this Python installation.

note: If you believe this is a mistake, please contact your Python
installation or OS distribution provider. You can override this, at
the risk of breaking your Python installation or OS dependencies, by
passing --break-system-packages.
```

---

## Environment

- Kali Linux (2024+)
- Python 3.11+
- pip3

---

## Root Cause

**PEP 668** — implemented in Python 3.11 and adopted by Kali in recent releases — marks the system Python environment as "externally managed." This means pip refuses to install packages globally to prevent conflicts with packages installed by `apt`.

When `apt` and `pip` both manage packages in the same Python installation, version conflicts can silently break system tools. PEP 668 blocks pip by default to prevent this.

---

## Diagnosis

```bash
# Confirm Python version
python3 --version

# Check if the EXTERNALLY-MANAGED marker file exists
ls /usr/lib/python3.*/EXTERNALLY-MANAGED
# If this file exists → pip is blocked system-wide

# Check where pip would install packages
pip3 show pip | grep Location
```

---

## Fix

**Fix 1 — The Flag (fastest — fine for a dedicated pentest VM)**
```bash
pip3 install requests --break-system-packages
pip3 install beautifulsoup4 --break-system-packages
pip3 install paramiko --break-system-packages
```

**Fix 2 — Install via apt instead (cleanest for system packages)**
```bash
sudo apt install python3-requests
sudo apt install python3-bs4
sudo apt install python3-paramiko
```

**Fix 3 — Use a virtual environment (best practice)**
```bash
# Create a virtual environment
python3 -m venv ~/pentest-env

# Activate it
source ~/pentest-env/bin/activate

# Now install freely — no flag needed
pip install requests
pip install beautifulsoup4
pip install paramiko

# Deactivate when done
deactivate
```

Add to `~/.zshrc` for auto-activation:
```bash
echo 'source ~/pentest-env/bin/activate' >> ~/.zshrc
```

**Fix 4 — Remove the restriction entirely (VM only)**
```bash
sudo rm /usr/lib/python3.*/EXTERNALLY-MANAGED
```

> ⚠️ Only on a dedicated VM. This permanently removes pip's protection on this system.

---

## Common Packages for Pentest Work

```bash
# Install all at once
pip3 install \
  requests \
  beautifulsoup4 \
  paramiko \
  python-dotenv \
  colorama \
  pwntools \
  --break-system-packages
```

---

## Routing Python Scripts Through Burp Suite

When scripting PortSwigger labs or testing targets, route all requests through Burp to see them live:

```python
import requests
import urllib3

# Silence the SSL warning when verify=False
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

proxies = {
    "http":  "http://127.0.0.1:8080",
    "https": "http://127.0.0.1:8080"
}

response = requests.get(
    "https://your-target.web-security-academy.net/login",
    proxies=proxies,
    verify=False   # Required — Burp's self-signed cert will be rejected otherwise
)

print(response.status_code)
print(response.text)
```

---

## Technical Security Analysis

The PyPI ecosystem — Python's public package repository — has become one of the most actively targeted software supply chain surfaces in existence. The attack model is straightforward and devastatingly effective: publish a package with a name that closely resembles a legitimate, widely-used package (`reqeusts` instead of `requests`, `colourama` instead of `colorama`, `python-dateutil` vs `dateutil`). Developers mistype, autocomplete fails, and the malicious package is installed silently.

Once installed, a malicious `setup.py` or a poisoned `__init__.py` runs arbitrary code at import time. Real examples pulled from PyPI by security researchers have included packages that exfiltrated environment variables (API keys, AWS credentials, SSH keys) to remote servers the moment they were imported, packages that replaced the `requests` library functions with versions that logged every HTTP request including authentication headers, and packages targeting CI/CD pipelines specifically — detecting GitHub Actions or Jenkins environment variables and stealing secrets.

The `--break-system-packages` flag bypasses the one protection layer that PEP 668 adds. It is the right choice on a dedicated VM, but it reinforces a habit worth examining: how carefully do you read package names before installing? On a pentest VM it does not matter much. On a development machine where you have AWS credentials, SSH keys, and VPN configurations — it matters considerably.

Best habit to build now: before installing any unfamiliar pip package, check its PyPI page for publication date, download count, and author history. A package published last week with 50 downloads and a generic description is a red flag regardless of how useful the name sounds. Tools like `pip-audit` and `safety` can check your installed packages against known vulnerability databases — worth adding to your workflow as you move toward professional engagements.

---

## Status

✅ Confirmed working — Kali Linux 2024+, Python 3.11 — `--break-system-packages` resolves immediately — August 2026
