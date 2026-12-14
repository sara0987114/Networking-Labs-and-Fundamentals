
# Networking Fundamentals Labs (Cisco Packet Tracer)

## Lab 02: Inter-VLAN Routing (Router-on-a-Stick) & DHCP

### Objective
Configure network segmentation using VLANs on a Layer 2 Switch, enable inter-VLAN communication through Router-on-a-Stick (802.1Q sub-interfaces), and automate IP address assignment using DHCP on a Cisco Router.

### Network Topology & Addressing
| VLAN ID | Department | Switch Ports | Network Subnet | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| VLAN 10 | Sales | Fa0/1 - Fa0/2 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | IT | Fa0/3 - Fa0/4 | 192.168.20.0/24 | 192.168.20.1 |

* Trunk Link: Switch Fa0/5 ↔ Router Gig0/0/0

### What I Implemented & Learned
1. Switch Configuration: Created VLAN 10 and VLAN 20, assigned PC ports to access mode, and configured Fa0/5 as a trunk port to carry tagged traffic (802.1Q) to the router.
2. Router-on-a-Stick: Enabled Gig0/0/0 and created sub-interfaces Gig0/0/0.10 and Gig0/0/0.20 with matching dot1Q VLAN IDs and gateway IPs.
3. DHCP Automation: Excluded gateway addresses (192.168.10.1 and 192.168.20.1) and configured separate DHCP pools (VLAN10 and VLAN20) to assign IP addresses dynamically.
4. Verification & Troubleshooting: Used show vlan brief, show interfaces trunk, and show ip interface brief to verify port states, renewed DHCP on hosts, and confirmed end-to-end connectivity via ping between VLAN 10 and VLAN 20.
