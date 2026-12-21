# CCNA - Routing and Switching

This folder contains my CCNA Routing and Switching assignment completed during training at TOPS Technologies.

## Assignment

### 1. Static Routing Concepts

**Topics Covered**

- Static Route Configuration
- Default Route Configuration
- Three-Router Network Setup
- Routing Table and Connectivity Testing
- Link Failure and Restoration Testing
  
**File:** `Static Routing Concepts Task.pdf`
  
---

### 2. Introduction to Dynamic Routing

**Topics Covered**

- Static vs Dynamic Routing
- RIP Version 2 Configuration
- Three-Router Network Setup
- Routing Updates and Route Verification
- Link Failure and Automatic Alternate Path Testing

**File:** `Introduction to Dynamic Routing Task.pdf`

---

### 3. Configuring RIP

**Topics Covered**

- Capturing RIP Updates in Cisco Packet Tracer Simulation Mode.
- Filtering the Event List to display RIP packets only.
- Capturing the RIP update from WAREHOUSE-R3 to OFFICE-R2.
- Analyzing advertised networks and RIP hop-count metrics.
- Verifying RIP routes using the show ip route rip command.
- Checking the 172.16.40.0/24 network with a hop count of 3 on SHOWROOM-R1.
- Saving and verifying the Packet Tracer configuration.

**File:** `Configuring RIP Task.pdf`

---

### 4. Introduction to OSPF Task

**Topics Covered**

- OSPF Dynamic Routing Configuration
- OSPF Process ID 1 and Area 0
- Router ID Configuration on All Three Routers
- Network Statements and Wildcard Masks
- OSPF Neighbor Adjacency and FULL State Verification
- OSPF Cost Configuration and Path Selection
- Routing Table Verification.
- OSPF Database Verification

**File:** `Introduction to OSPF Task.pdf`

---

### 5. Configuring OSPF Task

**Topics Covered**

- Simulated complete CORE-R1 failure by powering it OFF.
- Verified OSPF neighbour failure using show ip ospf neighbor.
- LABA-PC successfully pinged LABB-PC through the direct ABR-A to ABR-B link.
- SERVER-PC became unreachable during failure and reachable again after powering ON CORE-R1.
- Verified OSPF recovery and saved the Packet Tracer file and campus_ospf_proof.txt.

**File:** `Configuring OSPF Task.pdf`

---

### 6. Configuring OSPF Task

**Topics Covered**

- Created VLAN 10 (STAFF), VLAN 20 (LAB) and VLAN 30 (SMART), and assigned the six PCs to their respective VLANs.
- Verified VLAN membership and connectivity between PCs within the same VLAN.
- Created VLAN 99 (PARKING), assigned all unused ports to it and administratively shut them down.
- Tested VLAN separation by moving STAFF2 from VLAN 10 to VLAN 20 and verified ping failure.
- Restored STAFF2 to VLAN 10, confirmed ping success and saved the switch configuration with proof files.

**File:** `VLAN Concepts Task.pdf`

---

### 7. VLAN Trunking and Access Ports Task

**Topics Covered**

- Created VLANs 10, 20, 30 and 99 on all switches.
- Assigned PC ports to their respective VLANs.
- Configured trunk links with Native VLAN 99 and allowed VLANs.
- Verified same-VLAN communication and different-VLAN ping failure.
- Tested VLAN 30 removal and restoration, then saved all switch configurations.

**File:** `VLAN Trunking and Access Ports Task.pdf`

---

### 8. Inter-VLAN Routing Task

**Topics Covered**

- Created VLAN 10 (OPD), VLAN 20 (LAB) and VLAN 30 (BILLING) and assigned PC ports.
- Configured an 802.1Q trunk on SW-HOSP allowing VLANs 10, 20 and 30.
- Configured Router-on-a-Stick on HOSP-R1 using three subinterfaces and respective gateway IPs.
- Removed VLAN 20 temporarily, identified and fixed the trunk issue, and verified communication between all PCs.

**File:** `Inter-VLAN Routing Task.pdf`

---

### 9. Weekly Review and Practice Task

**Topics Covered**

- VLAN Configuration: Created VLANs 10 (SHIFT-A), 20 (SHIFT-B), 30 (SHIFT-C), 40 (SERVERS) and 99 (NATIVE) on both switches and assigned access ports.
- Trunk Configuration: Configured 802.1Q trunks between SW-FLOOR1, SW-FLOOR2 and BPO-R1, allowing VLANs 10, 20, 30, 40 and 99 with Native VLAN 99.
- Router-on-a-Stick: Configured router subinterfaces on BPO-R1 for VLANs 10, 20, 30 and 40, with Gi0/0.99 as the native VLAN without an IP address.
- Connectivity and Failure Testing: Verified inter-VLAN communication between all six devices. During router link failure, A1 could ping A2 but not B2. Connectivity was restored after enabling the router link.

**File:** `Weekly Review and Practice Task.pdf`

---

### 10. Wireless Standard & Configuration Task

**Topics Covered**

- Wireless Network Setup: Created HOTEL-LOBBY and HOTEL-ROOMS wireless networks with separate SSIDs, IP addresses and DHCP settings. Connected both laptops successfully.
- Channel Selection: Configured Channel 1 on HOTEL-LOBBY and Channel 6 on HOTEL-ROOMS to reduce wireless interference. Both laptops successfully pinged their routers.
- Wireless Security: Secured both SSIDs using WPA2-Personal authentication and AES encryption with the lab passphrase Tops@Lab123. Both laptops reconnected successfully.
- MAC Filtering: Enabled MAC Filtering on HOTEL-ROOMS and permitted only ROOM101-LAPTOP's MAC address. Verified that the authorised laptop could ping the router while INTRUDER-LAPTOP was denied access.

**File:** `Wireless Standard & Configuration Task.pdf`

---

### 11. Switching Basics Task

**Topics Covered**

- MAC Address Learning: Cleared both switches' MAC tables, pinged DEV1 to QA1 and verified dynamically learned MAC addresses.
- MAC Table Verification: Saved the MAC address table outputs of SW-DEV and SW-QA in mac_tables.txt.
- Frame Forwarding: Observed ARP broadcast and ICMP unicast forwarding in Simulation Mode and recorded the results in frame_forwarding_trace.txt.
- Static MAC Configuration: Configured QA2's MAC address 00D0.BC8C.B283 as a static entry on SW-QA Fa0/2 in VLAN 1 and verified connectivity with DEV1.  

**File:** `Switching Basics Task.pdf`

---

