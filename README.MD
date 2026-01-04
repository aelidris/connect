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