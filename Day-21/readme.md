# Day 21: Wireless & Mobile Security

## 📡 Why Wireless & Mobile Surfaces Matter
Unlike wired desktops inside a locked office, Wi-Fi broadcasts radio signals through the air where anyone nearby can listen, and smartphones carry your entire digital life—email, banking apps, and 2FA codes—across dozens of untrusted public networks every week.

* **Core Principle:** Same security fundamentals applied to new surfaces—encryption secures the radio link (Day 4), an evil twin is a Man-in-the-Middle attack (Day 6), smishing is social engineering (Day 10), and locking down phones and routers is hardening (Day 11).

---

## 🔐 Wi-Fi Encryption & Public Network Safety

### Wi-Fi Encryption Standards
| Standard | Security Status | Key Characteristics |
| :--- | :--- | :--- |
| **Open Network** | ❌ Unencrypted | Zero encryption; anyone nearby can intercept plain traffic. |
| **WEP** | ❌ Broken / Obsolete | Cracked in minutes with free tools—never use it. |
| **WPA2** | ⚠️ Moderate | Widely used, but vulnerable to offline password cracking if the passphrase is weak. |
| **WPA3** | ✅ Strong (Current) | Fixes offline dictionary/handshake cracking and provides modern encryption. |

### Staying Safe on Public Wi-Fi
* *"On free public Wi-Fi, you're not the customer—you're the packet capture."*
* **HTTPS vs. VPN:** HTTPS encrypts traffic to individual websites, whereas a **VPN** encrypts all traffic leaving your device.
* **Best Practice:** For sensitive tasks (banking, logins, work portals), bypass public Wi-Fi entirely and use your own **mobile hotspot**.

---

## ⚠️ Common Wi-Fi Attacks

* **Evil Twin Attack:** An attacker broadcasts a rogue Access Point using the exact same network name (SSID) as a trusted hotspot (e.g., `Airport_Free_WiFi`). Devices auto-connect to the stronger signal, routing all victim traffic through the attacker (**Wi-Fi Man-in-the-Middle**).
* **Eavesdropping / Packet Sniffing:** Capturing unencrypted traffic on open or WEP-protected networks.
* **Deauthentication (Deauth) Attacks:** Sending forged deauth packets to kick a target device off a legitimate router so it automatically reconnects.
* **WPA Handshake Capture & Offline Cracking:** Chaining a deauth packet with packet capture to grab the 4-way handshake during reconnection, then cracking weak Wi-Fi passwords offline.
* **Rogue Access Points:** Unauthorized wireless access points planted inside a corporate or home network.

---

## 🛡️ Securing Your Home Wi-Fi Router
1. **Enforce Strong Encryption:** Enable **WPA3** (or **WPA2** at minimum) with a long, complex passphrase.
2. **Change Default Admin Credentials:** Change the router's administrative login password—not just the Wi-Fi password.
3. **Update Firmware:** Install router firmware patches regularly to close known vulnerabilities.
4. **Disable Legacy Features:** Turn off **WPS (Wi-Fi Protected Setup)** and disable **remote administration**.
5. **Segment IoT & Guests:** Isolate smart home/IoT devices and guest users onto a separate guest network (preventing botnets like **Mirai**, which hijacked 600,000 devices via default credentials, from reaching primary devices).

---

## 📱 Mobile Device Security & Hardening

### Why Phones Are High-Value Targets
* Always on, always connected, easily lost or stolen, and packed with email accounts (password resets), banking apps, and **2FA/OTP codes** that protect every other account.

### Smartphone Hardening Checklist
* **Screen Lock:** Set a strong PIN or biometric lock with a short auto-lock timeout.
* **Updates:** Keep the mobile OS and all installed apps updated promptly.
* **Anti-Theft:** Enable **Find My Device** and **remote wipe** capabilities.
* **Trusted Sources Only:** Install apps strictly from official stores (Google Play Store / Apple App Store).
* **Enterprise Control (MDM):** Organizations use **Mobile Device Management (MDM)** on work phones to enforce encryption, screen locks, and instant remote wipe if a device is lost.

---

## 🔍 App Permissions, Malware & Physical Mobile Risks

### App Permissions (Least Privilege)
* Grant apps only the permissions required for their core function, and audit/revoke unused permissions regularly (e.g., a basic flashlight app requesting contacts, microphone, and location is harvesting data).

### Mobile Malware & Smishing
* **Mobile Malware:** Steals personal data, reads SMS/messages, or spies via camera and microphone—delivered through fake/cracked apps, sideloaded APKs, malicious links, and rare zero-click exploits (such as **Pegasus spyware**, which infected devices via a missed WhatsApp call without user interaction).
* **Smishing (SMS / Messaging Phishing):** Fraudulent texts on SMS or WhatsApp where small screens obscure URL warning signs (e.g., *"Your parcel is held, pay ₹49 customs"* lookalike links designed to steal card details).

### Physical & Proximity Risks
* **Juice Jacking:** Public USB charging ports can carry data alongside power—always use your own wall adapter or a power-only USB cable/data blocker.
* **Bluetooth Exposure:** Disable Bluetooth when not actively in use and never pair with unknown devices.

---

## 💻 Lab Activity: Personal Phone & Wi-Fi Security Audit
* **Objective:** Audit your personal smartphone (screen lock timeout, OS/app updates, app permissions, Bluetooth settings) and home Wi-Fi router (WPA2/WPA3 encryption, admin password, firmware version, WPS status, guest network isolation), and document every security fix made.
