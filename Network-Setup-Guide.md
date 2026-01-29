## Table of Contents

1. [Overview](#overview)
2. [Network Architecture](#network-architecture)
3. [Basic Network Setup](#basic-network-setup)
4. [Local Network Access](#local-network-access)
5. [HTTPS & Security](#https--security)
6. [Firewall Configuration](#firewall-configuration)
7. [Remote Access Scenarios](#remote-access-scenarios)
8. [Troubleshooting](#troubleshooting)
9. [FAQ](#faq)

---

## Overview

EDCoPTER can be accessed:
- **Locally** on your computer (default, no setup needed)
- **Over your home network** from other devices (tablets, phones, secondary computers)
- **Securely** using HTTPS encryption for sensitive networks

This guide walks you through setting up each scenario in a user-friendly way, without requiring technical expertise.

---

## Network Architecture

### How EDCoPTER Communicates

```
┌──────────────────────────────────────┐
│    Your Computer (EDCoPTER Host)    │
│                                       │
│  ┌─────────────────────────────────┐ │
│  │   EDCoPTER Application          │ │
│  │   (Port 4500 by default)        │ │
│  │                                  │ │
│  │  ◄─→ WebSocket Server (8088)    │ │
│  │  ◄─→ Express Server (HTTP/HTTPS)│ │
│  └─────────────────────────────────┘ │
│                  ▲                    │
│                  │                    │
│  ┌───────────────┴────────────────┐  │
│  │            EDCoPilot           │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
           │
           │ Network Connection
           │
┌──────────▼──────────────────────────┐
│  Other Devices (Phone, Tablet, PC)  │
│  Access via: http://host:4500       │
└─────────────────────────────────────┘
```

### Key Components

| Component | Purpose | Port | Security |
|-----------|---------|------|----------|
| **HTTP Server** | Web interface | 4500 | No encryption |
| **WebSocket** | Real-time commands | 8088 | Same as HTTP |
| **HTTPS Server** | Secure web interface | 4500 | SSL encrypted |
| **EDCoPilot** | Game data provider |  | Local TCP only |

---

## Basic Network Setup

### Default Configuration

When you first start EDCoPTER, it's configured for **local use only**. This means:
- ✅ EDCoPTER is accessible at `http://localhost:4500`
- ✅ Works on your local computer
- ❌ Not accessible from other devices on your network

### Access from Current Computer

**Step 1: Open your browser**
1. Open any web browser (Chrome, Firefox, Edge, Safari)
2. Type in the address bar: `http://localhost:4500`
3. Press Enter

**Step 2: You should see**
- EDCoPTER interface loads
- Connected to EDCoPilot (if running)
- Ready to use

That's it! No configuration needed for local use.

---

## Local Network Access

Use this setup when you want to access EDCoPTER from other devices on your home network (tablet during gameplay, phone for quick access, etc.).

### Step 1: Find Your Computer's IP Address

**On Windows:**
1. Press `Windows Key + R`
2. Type `cmd` and press Enter
3. In the command prompt, type: `ipconfig`
4. Look for "IPv4 Address" under your network adapter
5. It looks like: `192.168.1.100` (your exact number will vary)
6. Note this address down

**On macOS:**
1. Click Apple menu → System Settings
2. Go to Network
3. Select your connection (WiFi or Ethernet)
4. Look for "IP Address"
5. Note this address down

**On Linux:**
1. Open Terminal
2. Type: `hostname -I`
3. Your IP will be displayed (first one listed)
4. Note this address down

### Step 2: Open the EDCoPTER Server Control Panel

When you start EDCoPTER, a built-in Server Control Panel is automatically available in your browser:

1. **Start EDCoPTER** (edcopter.exe)
2. **Open your browser** and go to: `http://localhost:4500`
3. You'll see the **EDCoPTER Server Control Panel** with configuration options

### Step 3: Configure Network Access

**In the EDCoPTER Server Control Panel:**

1. Look at the **Configuration** section (left side of the panel)
2. Find the **"Select IP/MAC:"** dropdown
3. Choose your network interface from the list
   - The dropdown shows all available network adapters
   - Pick the one you want to use for network access
   - It will display the IP address and MAC address
4. The **"UI Server Port"** field shows your current port (usually 4500)
5. Click **"Save Configuration"** button
6. You'll see a confirmation that settings were saved
7. The server applies the new settings immediately

### Step 4: Connect from Other Devices

**From Another Computer/Phone on Your Network:**

1. Open a web browser
2. Type in the address bar: `http://YOUR.IP.ADDRESS:4500`
   - Replace `YOUR.IP.ADDRESS` with the address you noted in Step 1
   - Example: `http://192.168.1.100:4500`
3. Press Enter

You should see EDCoPTER!

### Step 5: Verify the Connection

**To confirm it's working:**
- You can control buttons from the remote device
- Game state updates appear in real-time
- All features work the same as locally

### Firewall Configuration

When you enable network access, your firewall may ask to allow EDCoPTER through. You have two options:

**Option A: Allow Through Firewall** (Recommended for home networks)
1. A firewall dialog may pop up when you save configuration
2. Click "Allow" or "Yes"
3. EDCoPTER is now accessible on your network

**Option B: Add Exception Manually** (If dialog doesn't appear)
See the [Firewall Configuration](#firewall-configuration) section below for detailed instructions on configuring your firewall.

---

## HTTPS & Security

### When to Use HTTPS

Use HTTPS (encrypted connection) when:
- ✅ Using EDCoPTER on tablet devices (required for Wake Lock API)
- ✅ Need screen to stay on during gameplay on mobile devices

Don't need HTTPS when:
- ❌ Only accessing on your desktop/laptop computer
- ❌ Only using on your local computer

### How HTTPS Works

HTTPS uses a **certificate** - a small file that encrypts communication and creates a secure context. On tablet devices, browsers require a secure HTTPS connection to access the Wake Lock API, which keeps the screen on during gameplay. EDCoPTER comes with pre-made certificates, so no complex setup is needed.

### Enabling HTTPS

EDCoPTER comes with built-in HTTPS support using self-signed certificates. HTTPS is automatically available and requires no configuration:

1. Simply access EDCoPTER using `https://` instead of `http://`
2. Example: `https://localhost:4500` or `https://192.168.1.100:4500`
3. Your browser will show a certificate warning (see below)

### Browser Certificate Warning

When accessing HTTPS with a self-signed certificate, browsers show a warning like:

```
Your connection is not private
NET::ERR_CERT_AUTHORITY_INVALID
```

This is **normal**. It simply means:
- The certificate is self-signed (not from a trusted authority)
- The connection IS encrypted
- No one can intercept your data

**It's safe to proceed.** Click:
- Chrome/Edge: "Advanced" → "Proceed to localhost"
- Firefox: "Advanced" → "Accept the Risk and Continue"
- Safari: "Show Details" → "visit this website"

### HTTPS with Network Access

**For Tablet Devices:**

If you're using EDCoPTER on a tablet to access from your home network and need the screen to stay on:

1. Start EDCoPTER on your gaming PC
2. In the Server Control Panel, select your network interface
3. Access from tablet using HTTPS:
   - Go to: `https://YOUR.IP.ADDRESS:4500`
   - Example: `https://192.168.1.100:4500`
4. Accept the certificate warning (see below)
5. Tablet now has wake lock capability - screen stays on during gameplay

**For Desktop Computers:**

HTTPS is optional for desktop access. You can use HTTP or HTTPS - both work fine:
- HTTP: `http://192.168.1.100:4500` (no wake lock needed on desktop)
- HTTPS: `https://192.168.1.100:4500` (works but not required)

**Note:** Using HTTPS with IP addresses will always show certificate warnings - this is normal and expected.

---

## Firewall Configuration

### Understanding Firewalls

A firewall is your computer's security system that controls which applications can use the network. You have two levels:

1. **Windows Firewall** (built into Windows)
2. **Third-party firewalls** (Norton, McAfee, Kaspersky, etc.)

### Windows Firewall

#### Automatic Configuration

When you first run EDCoPTER with network access enabled, Windows typically shows a dialog:

```
Windows Defender Firewall has blocked some features of this app

Do you want to allow this app to communicate across your network?
□ Private networks (recommended)
□ Public networks
```

**Recommended Selection:**
- ☑ Check "Private networks (recommended)"
- ☐ Leave "Public networks" unchecked
- Click "Allow access"

This allows EDCoPTER on your home network but blocks it from public networks.

#### Manual Configuration

If the dialog didn't appear or you need to reconfigure:

**Windows 10/11:**

1. Press `Windows Key` and search for "Firewall"
2. Click "Windows Defender Firewall with Advanced Security"
3. Click "Inbound Rules" on the left
4. Look for "EDCoPTER" in the list
5. If it exists and is disabled, right-click → "Enable Rule"
6. If it doesn't exist, create a new rule:
   - Click "New Rule" on right panel
   - Select "Program"
   - Click "Next"
   - Select "This program path"
   - Browse to your EDCoPTER installation
   - Click "Next"
   - Select "Allow the connection"
   - Check "Private" (leave "Public" unchecked)
   - Click "Next" → "Finish"

### Third-Party Firewalls

**Norton/LifeLock:**
1. Open Norton Security
2. Settings → Firewall
3. Notification Settings
4. Find EDCoPTER in notifications
5. Click "Allow" or add to exception list

**McAfee:**
1. Open McAfee Total Protection
2. PC Security → Firewall
3. Firewall Options
4. Find EDCoPTER
5. Click "Allow" or add as exception

**Kaspersky:**
1. Open Kaspersky Security
2. Protection → Firewall
3. Trusted Applications
4. Click "Add" and locate `edcopter.exe`
5. Set to "Trusted"

**Other Firewalls:**
Generally, look for:
- Firewall or Network Security settings
- "Trusted Applications" or "Exceptions"
- Find EDCoPTER executable
- Set as "Trusted" or "Allow"

### Port-Specific Firewall Rules

If your firewall uses port-based rules, you may need to allow:

| Port | Service | Rule |
|------|---------|------|
| 4500 | HTTP/HTTPS | Allow inbound TCP |
| 8088 | WebSocket | Allow inbound TCP |

**To add port rules (Windows Advanced Firewall):**

1. Open Windows Defender Firewall with Advanced Security
2. Click "Inbound Rules"
3. Click "New Rule" on right
4. Select "Port"
5. Click "Next"
6. Select "TCP"
7. Enter port number (e.g., 4500)
8. Click "Next"
9. Select "Allow the connection"
10. Check "Private" (leave "Public" unchecked)
11. Click "Next"
12. Name it "EDCoPTER Port 4500"
13. Click "Finish"

Repeat for port 8088.

### Testing Firewall Access

**To verify firewall isn't blocking EDCoPTER:**

1. Start EDCoPTER
2. Open browser on another device on your network
3. Try to access: `http://YOUR.IP:4500`
4. If you can access it, firewall is properly configured
5. If you get a timeout or "connection refused" error, firewall is likely blocking

---

## Remote Access Scenarios

### Scenario 1: Same Room, Different Devices

**Setup:**
- EDCoPTER on main gaming PC
- Want to access from tablet while playing

**Access from tablet:**
`http://192.168.1.100:4500` (use your computer's local IP)

**Security:** Good for home networks, no encryption needed
**Performance:** Fast, low latency

### Scenario 2: Different Rooms, Home Network

**Setup:**
- EDCoPTER in office on PC
- Access from living room on TV or another computer

**Access:**
`http://192.168.1.100:4500`

**Tips:**
- Use 5GHz WiFi for faster connection
- Ethernet for best performance if possible
- Same firewall rules apply

### Scenario 3: Remote Access Over Internet

**Setup:**
- Access EDCoPTER from outside your home network
- This is **advanced** and requires additional configuration beyond this guide

**Not Recommended Because:**
- Requires exposing your computer to the internet
- Security risks increase significantly
- Complex router configuration needed

**Safer Alternatives:**
- Use a VPN to access home network remotely
- Remote Desktop connection to your gaming PC
- Steam Remote Play (if on Steam Deck)

### Scenario 4: Steam Deck in Portable Mode

**Setup:**
- EDCoPTER running on main PC
- Steam Deck on WiFi, docked or portable

**Access from Steam Deck:**
1. Open Firefox or browser on Steam Deck
2. Navigate to: `http://192.168.1.100:4500`
3. Use touchscreen for button interaction

**Tips:**
- High-refresh WiFi recommended
- Portrait mode orientation better for tablets
- Keep gaming PC on same network

---

## Troubleshooting

### "Connection Refused" Error

**Symptoms:**
- Browser shows: "Unable to connect" or "Connection refused"
- Error message: "ERR_CONNECTION_REFUSED"

**Causes & Solutions:**

1. **EDCoPTER not running**
   - Start the EDCoPTER application
   - Wait 2-3 seconds for startup

2. **Wrong port number**
   - Check your config: is it `4500`?
   - Try: `http://localhost:4500` (if on same computer)

3. **Firewall blocking**
   - Check Windows Defender Firewall
   - Add EDCoPTER to allowed apps (see Firewall section)
   - Try disabling firewall temporarily (only for testing!)

4. **Wrong IP address**
   - Verify you're using correct IP
   - Run `ipconfig` again to confirm current IP
   - IPs can change if network resets

### "Cannot Connect to EDCoPilot" on Network

**Symptoms:**
- EDCoPTER loads on remote device
- But shows "Not connected to EDCoPilot"

**Causes:**
- EDCoPilot is on the computer running EDCoPTER (expected)
- Remote devices communicate through EDCoPTER to EDCoPilot (this works)

**Solution:**
- This is normal! Remote devices don't connect directly to EDCoPilot
- They connect to EDCoPTER, which bridges to EDCoPilot
- If you don't see any data in the UI:
  1. Verify EDCoPilot is running on the main computer
  2. Check Elite Dangerous is running
  3. In Server Controller, verify the EDCoPilot IP address is correct
  4. Wait a few seconds for data to transmit

### HTTPS Certificate Warning Too Scary

**Symptoms:**
- Browser shows scary-looking security warning
- Users don't want to proceed

**Explanation:**
- This is normal for self-signed certificates
- Data IS encrypted, just not verified by a certificate authority

**Solutions:**

1. **Ignore and continue** (safest for home networks)
   - Click "Advanced" → "Proceed anyway"
   - The connection is secure

2. **Use HTTP instead** (for home networks only)
   - Simply use `http://` instead of `https://` in the URL
   - Example: `http://192.168.1.100:4500` instead of `https://192.168.1.100:4500`
   - No warning, but connection not encrypted (fine for trusted home networks)

3. **Install certificate** (advanced, not recommended)
   - Not covered in this guide
   - Only needed for shared workplaces or complex networks

### Network is Too Slow

**Symptoms:**
- Buttons take time to respond
- Data updates are delayed
- Lag when clicking buttons

**Solutions:**

1. **Use Ethernet cable** (if possible)
   - WiFi is slower than Ethernet
   - Gaming PC should ideally be on Ethernet

2. **Check WiFi signal strength**
   - Move closer to router
   - Remove obstacles between device and router
   - Use 5GHz WiFi instead of 2.4GHz (faster but shorter range)

3. **Reduce network congestion**
   - Close bandwidth-heavy apps (video streaming, downloads, etc.)
   - Reduce number of devices on network

4. **Check other devices**
   - Someone else downloading large files?
   - Video streaming on another device?
   - Can impact your performance

5. **Restart router**
   - Unplug router for 10 seconds
   - Plug back in
   - Wait for restart (2-3 minutes)

### Can't Find Server Controller

**Problem:**
- Can't find the Server Control Panel
- Don't know how to access configuration settings

**Solution:**

The Server Control Panel is built directly into EDCoPTER and opens automatically:

1. **Start EDCoPTER** (edcopter.exe)
2. **Open your browser**
3. Go to: `http://localhost:4500`
4. The Server Control Panel loads automatically

No need to find files - it's already running with the application!

### Configuration Changes Don't Apply

**Problem:**
- Changed settings in Server Controller but nothing changed
- Still can't access from network

**Solutions:**

1. **Check the confirmation**
   - Did you click "Save Configuration"?
   - Look for a success message in Server Controller

2. **Verify the change took effect**
   - After saving, the new IP should be active
   - Try accessing from another device immediately

3. **Restart EDCoPTER if needed**
   - Close EDCoPTER completely
   - Wait 2 seconds
   - Reopen it
   - Try again

4. **Check Server Controller still shows correct values**
   - Open Server Controller again
   - Verify your IP/MAC selection is still there
   - If it reverted, something went wrong - try again

### Browser Shows Blank Page

**Problem:**
- Page loads but shows nothing
- No error message

**Solutions:**

1. **Check EDCoPilot is running**
   - Start EDCoPilot first
   - Wait for it to connect

2. **Check port is correct**
   - Config says 4500?
   - Verify no other app uses port 4500
   - Try different port in config

3. **Check browser cache**
   - Press `Ctrl + Shift + Delete` to clear cache
   - Or use "Incognito" mode to bypass cache

4. **Try different browser**
   - Chrome, Firefox, Edge all work
   - Try a different browser to isolate issue

5. **Check browser console for errors**
   - Press F12 to open Developer Tools
   - Go to Console tab
   - Check for red error messages
   - Screenshot and share in support

---

## FAQ

**Q: Do I have to enable network access?**
A: No. EDCoPTER works perfectly locally without any changes. Only enable if you need access from other devices.

**Q: Is it safe to enable network access?**
A: Yes, on your home network. Your firewall controls who can access it. Don't enable on untrusted networks (public WiFi, etc.).

**Q: Which is faster - HTTP or HTTPS?**
A: HTTP is slightly faster, but the difference is negligible. For tablet devices, use HTTPS to enable the Wake Lock API (keeps screen on). For desktop computers, HTTP is fine.

**Q: Can someone hack EDCoPTER if I enable network access?**
A: Unlikely on your home network (protected by firewall and router). Risk increases if exposed to internet. Never expose EDCoPTER directly to the internet without additional security.

**Q: How do I configure the network settings?**
A: Use the Server Controller edcopter.exe). No manual configuration files needed. Just open it and use the UI to change IP/MAC and port settings.

**Q: Can I access EDCoPTER from my phone's mobile network?**
A: No, unless you set up a VPN or remote desktop connection. Mobile networks can't directly access home network devices.

**Q: What if my ISP blocks port 4500?**
A: You can change the port to any number 1024-65535. Tell remote devices to use the new port: `http://192.168.1.100:5000`

**Q: My IP address keeps changing. What do I do?**
A: Your router can assign static IP addresses. This is router-specific and beyond this guide.

**Q: Can I use EDCoPTER on public WiFi?**
A: Not recommended. Public WiFi is insecure. Use a VPN if you absolutely need network access in public.

**Q: Do I need a domain name?**
A: No. Domain names are only needed for remote access from the internet (advanced scenario, not covered here).

**Q: What's the difference between HTTP and HTTPS again?**
A: HTTP sends data unencrypted (plain text), anyone on the network could see it. HTTPS encrypts data, much safer. For home networks, HTTP is fine; for internet access, use HTTPS.

---

### Advanced Configuration

### Custom Port

To use a different port (e.g., 5000 instead of 4500):

1. Start EDCoPTER and go to `http://localhost:4500`
2. In the **Configuration** section, find "UI Server Port"
3. Change the value from 4500 to 5000
4. Click "Save Configuration"
5. Access at: `http://localhost:5000`

### Specific Network Interface

The Server Control Panel automatically detects all your network adapters:

1. Start EDCoPTER and go to `http://localhost:4500`
2. In the **Configuration** section, find "Select IP/MAC:" dropdown
3. Choose the specific network interface you want to use
4. Click "Save Configuration"
5. This binds EDCoPTER to that specific interface only

### Checking EDCoPilot Connection

The Server Control Panel shows your EDCoPilot configuration:

1. Start EDCoPTER and go to `http://localhost:4500`
2. In the **Configuration** section, look for "EDCoPilot IP Address"
3. Verify it's set to where your EDCoPilot is running (usually 127.0.0.1 on same computer)
4. If EDCoPilot is on a different computer, change this to that computer's IP
5. Click "Save Configuration"

---

## Security Best Practices

### Home Network
- ✅ Allow network access
- ✅ Use private networks only in firewall
- ✅ HTTP is fine (no encryption needed)
- ✅ Behind router/firewall protection

### Public Networks
- ❌ Never enable network access on public WiFi
- ❌ Never expose to internet directly
- ✅ Use VPN to remote desktop into gaming PC
- ✅ Use Steam Remote Play if available

### Internet Access
- ❌ Don't port forward directly to EDCoPTER
- ✅ Use VPN solution instead
- ✅ Enable HTTPS if using tunnel
- ✅ Use strong authentication if available

---

## Getting Help

### Check These First
1. Is EDCoPTER running? (see it in taskbar or system tray)
2. Did you go to `http://localhost:4500` in your browser?
3. Can you see the Server Control Panel?
4. Did you click "Save Configuration" after making changes?

### Provide This Information
- Your OS (Windows 10/11, macOS, Linux)
- Your IP address (from "Find Your Computer's IP Address" section)
- Screenshots of Server Controller settings
- The exact error message
- Steps you took to configure network access

### Resources
- EDCoPTER GitHub: Check Issues section
