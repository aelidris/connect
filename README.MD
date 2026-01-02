# Connect

**Repository:** [https://learn.zone01oujda.ma/git/aelidris/connect](https://learn.zone01oujda.ma/git/aelidris/connect)

---

## 📖 Background Information
To communicate over a network, a computer must have an IP address. 
- **Static IP:** The computer chooses its own IP address.
- **Dynamic IP:** The computer asks a DHCP server to assign one.

Generally, clients (smartphones, laptops, etc.) rely on DHCP servers to have a dynamic IP address, while servers typically have a static IP address.

---

## 💻 Infrastructure Setup

For this project, you will need to configure the following 3 Virtual Machines:

**VM Names (VirtualBox / UTM):**
1. `01_connect_box`
2. `01_connect_machine1`
3. `01_connect_machine2`

## Problem

Both **machine1** and **machine2** are configured with the same static IP address:


This IP address conflict causes packet loss and results in unreliable network communication.

---

## Objectives

The goal is to fix the network issue by completing the following tasks:

### 1. Avoid the IP Conflict
- Change the IP address of **machine2**
- Ensure that each machine has a unique IP address on the network

### 2. Use Dynamic IP Assignment
- Configure **machine2** to use **DHCP**
- Allow the **box DHCP server** to automatically assign an IP address

---

## Expected Result

After completing the configuration:

- **machine2** receives a unique dynamic IP address
- Packet loss is significantly reduced
- Internet connectivity becomes stable

### Network Topology
```text
        N E T W O R K S                C O M P U T E R S
_______________________________     ________________________

.-----------------------------.
|          Internet           |
'-----------------------------'
               ^
               |
               v
.-----------------------------.
|              NAT            |
|                             |
|         DHCP server         |     .----------------------.
|          DNS server         |     |         box          |
|                             |     |                      |
|              (10.0.2.2) NIC |<--->|  INT_2 (10.0.2.15)   |
|                             |     |   ^                  |
'-----------------------------'     |   |                  |
.-----------------------------.     |   |                  |
|      Internal Network       |     |   | DHCP server      |
|                             |     |   v                  |
|                           |<----->|  INT_1 (192.168.0.1) |
|                           | |     |                      |
|                           | |     '----------------------'
|                           | |     .----------------------.
|                           | |     |       machine1       |
|                           | |     |                      |
|                           |<----->|  INT_1 (192.168.0.2) |
|                           | |     |                      |
|                           | |     '----------------------'
|                           | |     .----------------------.
|                           | |     |       machine2       |
|                           | |     |                      |
|                           |<----->|  INT_1 (192.168.0.2) |
|                             |     |                      |
'-----------------------------'     '----------------------'

```
---

## 🔍 Diagnostic Commands

To verify the current IP address of your machine, use one of the following methods:

* **Method 1:** `hostname -I` (Quick view)
* **Method 2:** `ip addr show` (Detailed view)

---

## 💡 Solutions

### 1. Manual Resolution (Static IP Change)
To quickly resolve the IP conflict without rebooting, manually move `machine2` to a unique address and restore the gateway:

```bash
# 1. Remove the old, conflicting IP
ip addr del 192.168.0.2/24 dev enp0s3

# 2. Add a new, unique IP
ip addr add 192.168.0.3/24 dev enp0s3

# 3. Restore the default gateway (internet route)
ip route add default via 192.168.0.1 dev enp0s3

```

### 2. Make the IP Address Dynamic (DHCP)

To permanently avoid IP conflicts, configure the network interface to obtain an IP address automatically.

#### Open the network configuration file:

```bash
nano /etc/network/interfaces
```

Locate the static configuration (example):
```
iface eth0 inet static
    address 192.168.0.2
    netmask 255.255.255.0
Change it to use DHCP:
    iface eth0 inet dhcp

Restart the networking service:
    /etc/init.d/networking restart

If the IP address is still not assigned, manually restart the network interface:
    ifdown enp0s3
    ifup enp0s3



