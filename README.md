# Subnetting Lab 2 – Cisco Packet Tracer

## 📌 Description
This lab demonstrates IPv4 subnetting, router-to-router serial links, and end-to-end connectivity using Cisco Packet Tracer.  
The network is designed by subnetting a single /24 network into multiple subnets using /26, /28, and /30 masks.

---

## 🧠 Concepts Covered
- IPv4 Subnetting
- /26, /28, and /30 subnet masks
- Point-to-point serial links
- Router interface configuration
- Clock rate configuration on DCE serial interfaces
- Static routing / connectivity testing
- End-to-end communication using ICMP and HTTP

---

## 🌐 Network Design
- Base network: `192.168.1.0/24`
- LAN subnets created using `/26`
- WAN serial links using `/30`
- Routers configured with first/last usable IP addresses
- Internet router providing DHCP and external access

---

## 🛠 Devices Used
- Cisco ISR Routers
- Cisco 3650 Switches
- PCs and Servers
- Serial and Ethernet links

---

## 🔧 Configuration Highlights
- Routers configured with correct subnet masks
- Serial interfaces enabled using `no shutdown`
- Clock rate configured on DCE interfaces
- Successful ping between internal networks and external servers
- DNS and HTTP connectivity tested using browser and ping

---

## ✅ Verification
- All router interfaces show **up/up**
- PCs can ping internal and external servers
- Access to `cisco.com` and `facebook.com` verified

---

## 📂 How to Use
1. Download the `.pkt` file
2. Open it in **Cisco Packet Tracer**
3. Review IP addressing and routing
4. Test connectivity using `ping` and web browser

---

## 📸 Topology
See `topology.png` for the full network layout.

---

## 🎯 Learning Outcome
This lab helped reinforce practical subnetting skills and real-world routing scenarios commonly used in enterprise networks.
