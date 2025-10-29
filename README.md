# 🖥️ DHCP on Windows Server

Automatically assigns IP addresses to devices on a network, like a librarian handing out temporary book IDs to visitors.

---

## 📡 What is DHCP

**DHCP (Dynamic Host Configuration Protocol)** is a network management protocol used to automatically assign IP addresses and related configurations (subnet mask, default gateway, DNS) to client devices.

### 🎯 Purpose
- Automates IP address assignment
- Reduces manual configuration errors
- Ensures efficient communication across the network

### 🌟 Key Benefits
- Centralized management
- Faster device onboarding
- Supports dynamic and static IP allocation

---

## ⚠️ Real-Time Issues Faced by IT Professionals

Devices aren’t receiving IP addresses and show **APIPA addresses (169.254.x.x)**, which means they couldn’t reach a DHCP server.

---

## 🔍 Common Root Causes

- DHCP service stopped or not running  
- DHCP scope misconfigured (wrong subnet, mask, or range)  
- DHCP server not authorized in Active Directory  
- Incorrect IP helper configuration on routers  
- Firewall blocking DHCP traffic (UDP ports 67 & 68)  
- Exhausted IP pool  

---

## 🛠️ Step-by-Step Troubleshooting Guide

1. **Verify DHCP Service** (`services.msc`)  
2. **Check Scope Configuration** (subnet, mask, range)  
3. **Authorize DHCP Server** in Active Directory  
4. **Verify Leases** (`Get-DhcpServerv4Lease`)  
5. **Check Connectivity** (`ip helper-address`)  
6. **Restart DHCP Service** (`net stop/start dhcpserver`)  
7. **Review Event Viewer logs** for errors  

---

## ✅ Best Practices

- Use DHCP reservations for critical devices  
- Configure failover for high availability  
- Regularly monitor IP pool utilization  
- Secure DHCP with MAC filtering and DHCP snooping  

---

## 💻 PowerShell Commands

```powershell
Install-WindowsFeature –DHCP –IncludeManagementTools
Add-DhcpServerv4Scope –Name LAN –StartRange 192.168.1.10 –EndRange 192.168.1.255 –DefaultGateway 192.168.1.1
