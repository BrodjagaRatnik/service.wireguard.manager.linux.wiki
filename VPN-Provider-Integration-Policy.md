### 📘 VPN Provider Integration Policy

This page outlines the strict technical standards required for adding new VPN provider integrations into the WireGuard Manager (Linux Desktop) addon. 

To keep this open-source project maintainable, fast, and free of architectural clutter, **new provider integrations will only be considered if their backend infrastructure meets modern, clean development standards (like NordVPN).** 

If a provider relies on messy, multi-layered, or dynamic handshake mechanisms, it will be rejected. 

---

### 🟢 What We Accept (The "Good Stuff")

We look for clean, predictable, and standard implementations. A provider will be considered if it features:

* **Flat Public JSON Endpoints:** A single, publicly reachable URL that outputs a straightforward, flat list of servers, their target hostname IPs, and their active protocols. 
* **Static Profile Generation:** The provider allows the extraction of a permanent Private/Public key pair from your account dashboard. The configuration profiles can be compiled instantly on local storage without calling active background helper tools.
* **Standard DNS Compatibility:** The endpoints respect standard WAN/LAN routing rules and allow clean public DNS routing inside the tunnel boundaries.

---

### 🔴 What We Reject (The "Grief Standards")

We will not spend days reverse-engineering closed, broken, or undocumented backend platforms. A provider is automatically disqualified if it uses:

* **Deeply Nested Regional Protocols:** Massive, nested dictionary trees that force the add-on to spend valuable CPU cycles filtering across overlapping open-source protocols.
* **Dynamic Node Registration Handshakes:** The infrastructure requires the addon to execute dynamic API requests over local server ports (e.g., hitting individual endpoint nodes on port 1337 to complete token handshakes). _Port 1337? "Leet?" my ass—I am the leet! hacker doing all the heavy lifting to fix their broken certificate rules here._
* **Proprietary Network Blocks:** The servers actively block standard data packet structures, or require internal fallback maps just to keep name resolution working.
* **Closed/Hidden Source Code:** If your provider requires a proprietary, closed-source client app to connect or fetch profiles, it cannot be integrated into this native Kodi service.

---

### 🔒 Requirements for Adding New VPN Providers

To add and maintain support for a specific VPN provider (such as NordVPN, PIA, or any other VPN provider) within this LibreELEC WireGuard (Linux Desktop) add-on, the following conditions must be met:

* **Active Account Required**: The developer must have active access to the VPN provider's service to write, test, and debug the integration code.
* **No Self-Funding**: The developer will not use personal funds to purchase subscriptions for the sole purpose of adding a provider to the add-on.
* **Support Options**: To request a new provider integration, users or the provider itself must choose one of these two options:
    * **Provide Access**: Supply a valid, working test account for the developer to use during development and future maintenance.
    * **Fund a Subscription**: Pay for at least one month (or the duration of development) of the provider's service for the developer.

*Integrations will not be considered or updated until account access or funding is verified.*

---

### 📥 How to Request a New Provider

If your desired provider meets all the green-lit requirements above:

1. Open a new **Feature Request** using the official issue form template.
2. Provide direct links to the provider's official, open public API developer documentation.
3. Provide a working sample of a raw, unedited JSON server-list array response.