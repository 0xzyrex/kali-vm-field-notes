# GUI Apps Fail as Root — X11 Permission Denied

## Problem

Any GUI application launched from a root terminal fails silently or with errors like:

```
Authorization required, but no authorization protocol specified
Cannot open display: :0
No protocol specified
qt.qpa.xcb: could not connect to display :0
```

Affects: Flameshot, Wireshark, Burp Suite (GUI launch), gedit, any X11 app.

---

## Environment

- Kali Linux VM (VirtualBox)
- Running as root (Kali default)
- Any graphical tool launched from terminal

---

## Root Cause

X11 is the Linux display server. It controls which processes are allowed to draw to the screen using two mechanisms:

1. **`xauth` cookies** — cryptographic tokens that prove a process has permission to use the display. Generated at login and stored in `~/.Xauthority`. Root's copy often doesn't match the display session's cookie.

2. **`xhost` access control list** — a whitelist of users/hosts allowed to connect to the display server. By default, only the session owner is listed.

When Kali runs as root and a GUI app tries to connect to `:0`, it fails one or both checks — the display server refuses the connection.

---

## Diagnosis

```bash
# Check if DISPLAY is set
echo $DISPLAY
# Good: :0
# Bad: empty

# List current xauth cookies for root
xauth list
# If empty or no entry for :0 → cookie mismatch

# Try connecting to display directly
xdpyinfo -display :0
# If it fails with "unable to open display" → X11 is blocking you

# See who owns the current display session
who
# Shows which user opened the graphical session
```

---

## Fix

**Fix 1 — Allow root to use X server (quickest)**
```bash
xhost +local:root
```

**Fix 2 — Export DISPLAY and run**
```bash
export DISPLAY=:0
your-gui-app
```

**Fix 3 — Merge xauth cookie from the session owner**
```bash
# Find the real user who owns the display
who

# Copy their Xauthority cookie to root
xauth merge /home/yourusername/.Xauthority
```

**Fix 4 — Full combined fix**
```bash
export DISPLAY=:0
xhost +local:root
export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/0/bus
your-gui-app
```

---

## Permanent Fix

```bash
echo 'export DISPLAY=:0' >> ~/.zshrc
echo 'export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/0/bus' >> ~/.zshrc
echo 'xhost +local:root 2>/dev/null' >> ~/.zshrc

source ~/.zshrc
```

> `2>/dev/null` suppresses a harmless warning that fires if the desktop hasn't loaded yet when the shell starts.

---

## Critical Distinction — `xhost +local:root` vs `xhost +`

| Command | What It Allows | Risk |
|---|---|---|
| `xhost +local:root` | Only local root processes | ✅ Acceptable in VM lab |
| `xhost +local:` | Any local user process | ⚠️ Moderate |
| `xhost +` | **Anyone on the network** | ❌ Never do this |

`xhost +` with no argument disables all access control on the display. Every machine on your network can now render to your screen.

---

## Technical Security Analysis

The X11 display protocol was designed in the 1980s for trusted university networks. It was never built with adversarial environments in mind — and that design debt has never fully been repaid.

An attacker with local access to a machine running an open X11 display can do far more than just see the screen. Using standard tools like `xwd`, `xdotool`, and `xinput`, they can silently capture screenshots of every window, inject keyboard events to type commands into other applications, and record every keystroke including passwords typed into GUI applications. None of this requires root. None of it touches the filesystem in a way most monitoring tools would flag. It is all legitimate X11 protocol usage.

The historical real-world version of this attack is `xspy` and `xkey` — tools that hook into X11's `XGrabKeyboard` and `XQueryKeymap` to capture input from any window on the display. They were used in early 2000s Unix intrusions as persistence mechanisms because they were invisible to `ps` listings on some systems, and they produced clean credential dumps from GUI login forms.

The specific danger of `xhost +` is that it re-enables this attack surface over the network. Port 6000 (X11's default) needs only to be reachable. If you ever run `nmap -sV` on a machine and see `6000/tcp open X11`, that machine has an exposed display server — and depending on its `xhost` rules, it may be completely open. In cloud environments, this has led to full account compromise via screenshot capture of browser windows showing authenticated sessions.

For a pentest VM the risk is contained. But develop the habit of always scoping your `xhost` rules tightly — the mental model you build in the lab is the one you carry into production environments.

---

## Status

✅ Confirmed working — Kali Linux VM, VirtualBox, Windows 11 host — August 2026
