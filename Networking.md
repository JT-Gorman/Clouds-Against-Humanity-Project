# Networking
## Table of Contents
1. [ZTNA and VPNs](#ztna-and-vpns)
2. [CIDR Notation](#cidr-notation)

## ZTNA and VPNs

**Zero Trust Network Architecture (ZTNA)** - answers the question, "Right now, is this person allowed to reach this host on this port? \
<img width="2400" height="1059" alt="image" src="https://github.com/user-attachments/assets/f78fad3a-1d79-43a7-82f3-f9ac4538176d" /> \
**Remote Access VPN** - is this person allowed on the network?

<img width="2400" height="288" alt="image" src="https://github.com/user-attachments/assets/a5c5e795-abc1-4c9b-91f0-a53e5915b95e" />

### Problems with remote access VPNs
1. The front door is on the internet
   - A VPNs job is to let remote users in. However, remote users can be anywhere so the VPN concentrator has to listen on a public port and accept packets from **everyone**
   - Before a user is verified, the concentrator has to parse your connection attempt. That parsing code is the pre-authentication attack surface
   - The VPN is the device that grants access to the kingdom, but it is the most exposed thing on it
2. Authentication grants network reach, but not resource reach
   - Once authenticated, the concentrator gives it a virtual network interface and routes into the private network. From there your laptop is essentially a node on the internal network
       - **Network reach**: means you can reach IPs within a certain ranges
       - **Resource reach**: means that you can use this specific application, as this specific user, for this specific reason
   - Why is network reach an issue?
     - After a user is authenticated, they are given route to a subnet but which hosts and ports they can access depends on internal firewalling, segmentation, and per-host access controls
     - In real networks, this is typically poorly managed which means a lot of time a VPN user can reach more than they should
     - In the diagram above for example, the web host, database, admin panel and the forgotten unpatched box are all reachable. The user accessed from the web app but the route covers the entire subnet
### Attack Vector for VPNs
If you put the two issues listed above together, they form the real problem
1. An attacker exploits the concentrator - steals user's VPN creds and logs in
2. Now they are inside, with a route to everything in the subnet
3. They scan internally, find the forgotten unpatched box, and move laterally
   
### VPN vs ZTNA
**VPN**
- Listens on a public port and accepts packets from everyone
- Grants a network route to a subnet
- Validates the user 
- Can reach apps whether authorized or unauthorized on the network 

**ZTNA**
- Typically uses outbound only connections from the app side to a broker, eliminating the inbound listener to scan
- Grants access to specific applications, evaluated per request
- Validates the user, machine, and context continuously
- Unauthorized apps are not reachable or visible

### Analogy to Remember 
**VPN** - getting a keycard at the front desk that opens the lobby and every locked door inside

**ZTNA** - a keycard that only grants you access to the one room you have a reason to be in AND the building's entrance is not visible from the street

## CIDR Notation

**CIDR Notation** - is a short way of writing an IP address range \
Example: 192.168.1.0/24
- The first 24 of 32 bits identify the network
- This leaves 8 bits for hosts
- Meaning hosts can cover 192.168.1.0 - 192.168.1.255
- 256 addresses in which 254 of them are usable
- First address identifies the network and the last is the broadcast

**The bigger the number after the slash, the smaller the range** 
| CIDR | Subnet mask | Total addresses |
|------|-------------|-----------------|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /28 | 255.255.255.240 | 16 |
| /32 | 255.255.255.255 | 1 (a single host) |
