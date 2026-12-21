# Networking
## Table of Contents
1. [ZTNA and VPNs](#ztna-and-vpns)
2. [CIDR Notation](#cidr-notation)
3. [Ports and Listening](#ports-and-listening)
4. [TCP and UDP](#tcp-and-udp)
5. [Subnetting](#subnetting)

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

## Ports and Listening

A port gets a packet to the correct program on the machine \
An address gets that packet to the correct machine 

**Programs and Ports**
- A program that wants to receive connections listens on a port
- Conventional ports such as 22 (SSH), 80 & 443 (web traffic)
- Nothing listens on a port unless a program asks to
- A port nobody is listening on is closed

**An attacker can only talk to a program that is listening**
- A machine with no listening programs reachable from the internet has nothing to attack from the internet

## TCP and UDP
Are the two main transport protocols, each designed for different reliability and performance requirements
- TCP is a connection oriented protocol that guarantees reliable, ordered delivery best suited for accuracy critical applications
- UDP is a connectionless protocol that prioritizes speed over reliability ideal for real-time. latency sensitive applications

| TCP | UDP |
|----------------------------------------------|----------------------------------------------|
|Connection-oriented uses a three way handshake | Connectionless, no handshake |
| Guarantees reliable data delivery | Does not guarantee reliable data delivery |
| Slower due to higher overhead | Faster with minimal overhead |
| Does not support broadcasting or multicasting | Supports broadcasting and multicasting |
| Used by HTTP, HTTPS, FTP, SMTP | Used by DNS, DHCP, VoIP, streaming |

**TCP (Transmission Control Protocol)** - 

## Subnetting

**Subnetting** - is the process of dividing a network into smaller networks called subnets

**Why subnet?**
Subnetting allows admins to separate a network into smaller networks to improve security, improve performance, andallow for efficient IP address usage 
- **Security:** creates boundaries where admins can control traffic
- **Performance:** limits how far broadcast traffic travels
- **Efficiency:** sizes each address range to what is actually needed
- 
For example, you may not want HR on the same subnet as IT, so you give each department its own subnet. Broadcast traffic stays within each one, while traffic between them passes through a router or firewall, where rules decide what is allowed.

[**Subnetting Hack**](https://youtu.be/5WfiTHiU4x8?si=dwpem_onFrTUJAWf)

Notes from [**Subnetting Hack**](https://youtu.be/5WfiTHiU4x8?si=dwpem_onFrTUJAWf)

**IP: 192.168.1.166**
**Subnet Mask: 255.255.255.0**
- Each number separated by a dot is called an Octet
- This subnet mask tells us that the first three numbers in out IP (192.168.1) will stay the same. Looking at the chart from earlier, this tells us that there is 256 available hosts in this network
- 255 tells us the number won't change
   - So the first three numbers of our IP (192.168.1) won't change
   - This is called the **Network Portion**
- 0 tells us this number can change
   - This is called the **Host Portion**
- There are always three IP addresses that are reserved:
   1. The first IP in your network, the **network address** (in this case - 192.168.1.0)
   2. The last IP in your network, the **broadcast address** (in this case - 192.168.1.255)
   3. The default gateway, the router 

**Analogy** \
Think of the **Network Portion** as the street name and the **Host Portion** as the house number
- Example: 123 Sesame Street

Say your phone (192.168.1.166) reaches out to your TV (192.168.1.167). Your phone will look at the TV's network portion of the IP to see if it is in the same network which it is. Then reaches out to that address.

Now say your phone reaches out to Netflix (3.225.92.8). Your phone will look at the network address portion, see it does not fall on the same network so then it reaches out to the **Default Gateway**.
- **Default Gateway**: is the node that forwards packets from the source to another network when the host/router does not know where the destination is present
   - The default gateway is either a router or firewall with routing setup on it








