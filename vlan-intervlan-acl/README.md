# Small Enterprise Network Design & Troubleshooting  
## ABC Solutions – Head Office Network

## 📌 Overview
ABC Solutions is a small enterprise with a single Head Office and two internal departments:
- Human Resources (HR)
- Information Technology (IT)

The goal of this project is to design a **secure, scalable, and manageable network** that:
- Segments departments using VLANs
- Allows **secure inter-VLAN communication**
- Provides **internet access**
- Follows **basic network security best practices**
- Supports **troubleshooting and future growth**

---

## 🏢 Network Requirements
- Logical separation between HR and IT departments
- Controlled inter-VLAN communication
- Centralized internet access
- Basic perimeter and internal security
- Simple design suitable for a small enterprise

---


### Network Devices
| Device | Model | Quantity | Purpose |
|------|------|---------|--------|
| Router | Cisco 2911 | 1 | Inter-VLAN routing, NAT, internet gateway |
| Switch | Cisco 2960 | 1 | VLAN segmentation, access switching |
| PCs | End Devices | 6 | User workstations |
| Server | Generic Server | 1 | Connectivity & service testing |

---

## 🖥 End Devices Distribution

### HR Department
- HR-PC1
- HR-PC2
- HR-PC3

### IT Department
- IT-PC1
- IT-PC2
- IT-PC3

### Test Server
- Application / Ping / Service testing server
