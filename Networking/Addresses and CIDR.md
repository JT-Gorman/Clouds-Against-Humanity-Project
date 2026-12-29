# Addresses
Internet Protocol (IP), assigns a unique address to each device within a network. This enables the device to communicate over the internet.\n
There are two main protocols:

1. IPv4 - before IPv6, uses 32 bit addresses. Provides over 4.3 billion unique addresses, most of which are nearly taken
2. IPv6 - after IPv4, uses 128-bit addresses. Offers a larger address space to overcome the IPv4 addresses being taken

# Classless Inter Domain Routing (CIDR)
Typically just referred to as CIDR, is a notation that writes an IP range as an address, slash, and the number of leading bits fixed as the network portion.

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

Ex: 192.168.1.0/24
- The first 24 bits are the network
- Leaving 8 bits for hosts
- 192.168.1.0 - 192.168.1.255 (265 addresses)

The bigger the number after the slash the smaller the range of available addresses for hosts

**How are addresses determined?**
Total number of addresses = 2^(32 - prefix)

32 = the total number of bits in an IPv4 address

**How is 32 found?**
An address such as 192.168.1.0 is four octets
- Octet: is a group of 8 bits (separated by .)
- IPv4 addresses have 4 octets (4 X 8 = 32)

## Steps to Find IPv4 Addresses by Hand
1. Find the host bits
   - **Host Bits** = 32 - prefix
2. Get the addresses
   - **Addresses** = 2 to the power of the **host bits**
3. **Block size**
   -

## [NetworkChuck Subnetting Video](https://youtu.be/2-i5x8KCfII?si=Ul-AafFVdMpTlDHA)
### Translating Bits to Addresses
1. Build the Chart
   
| 128 | 64  | 32  | 16  | 8   | 4   | 2   | 1   |
|-----|-----|-----|-----|-----|-----|-----|-----|
| 2^7 | 2^6 | 2^5 | 2^4 | 2^3 | 2^2 | 2^1 | 2^0 |

2. Line Up Bits With the Chart
Ex:11000000.10101000.00000001.00010101

1 = "on"\
0 = "off"

128 = 1 "on"\
64 = 1 "on"\
32 = 0 "off"\
16 = 0 "off"\
8 = 0 "off"\
4 = 0 "off"\
2 = 0 "off"\
1 = 0 "off"

3. Add the Numbers that Were "On"
129 + 64 = 192

First part of the address is 192

Translate the rest of the address: 192.168.1.21

### Translating Decimal to Binary
1. Use the Chart

| 128 | 64  | 32  | 16  | 8   | 4   | 2   | 1   |
|-----|-----|-----|-----|-----|-----|-----|-----|
| 2^7 | 2^6 | 2^5 | 2^4 | 2^3 | 2^2 | 2^1 | 2^0 |

Address: 172.16.34.3

2. Start subtracting
Can you subtract 128 from 172? Yes, subtract
- 172 - 128 = 44

172 is now "on"
- 1 

Can you subtract 44 from 64? No, so it is "off"
- 0

Can you subtract 44 from 32? Yes, so it is "on"
- 44 - 32 = 12
- 1

Can you subtract 12 from 16? No, so it is "off"
- 0

Can you subtract 12 from 8? Yes, so it is "on"
- 12 - 8 = 4
- 1

Can you subtract 4 from 4? Yes, so it is "on"
- 4 - 4 = 0
- 1

Can't subtract 0 from 2 or 1 so they will be "off"
- 0
- 0

3. Translate to Binary
172.16.34.3 = 10101100


