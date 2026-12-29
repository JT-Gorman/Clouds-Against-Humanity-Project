# Addresses
Internet Protocol (IP), assigns a unique address to each device within a network. This enables the device to communicate over the internet.\n
There are two main protocols:

1. IPv4 - before IPv6, uses 32 bit addresses. Provides over 4.3 billion unique addresses, most of which are nearly taken
2. IPv6 - after IPv4, uses 128-bit addresses. Offers a larger address space to overcome the IPv4 addresses being taken

# Classless Inter Domain Routing (CIDR)
Typically just referred to as CIDR, is a notation that writes an IP range as an address, slash, and the number of leading bits fixed as the network portion.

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
3. Block size
   -

## [NetworkChuck Subnetting Video](https://youtu.be/2-i5x8KCfII?si=Ul-AafFVdMpTlDHA)
1. Build the chart
   
| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|-----|----|----|----|---|---|---|---|
