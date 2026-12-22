# Intro to the Cloud

## Basic Definition
In simple words, the Cloud is a group of computers accessed through the internet, eliminating the need for self hosted hardware, that run various services such as storage, computing, databases, networking, software apps, and more

### Core Cloud Services
**Virtual Machine (VM)** - part of a physical server that acts as a standalone machine. It has its own CPU share, memory, disk, OS, and network address

**Object Storage** - a place to store files, reached over HTTPS with an access key. No OS and no disk

**Serverless Functions** - code that you write and manage but you are not responsible for the server that is running the services. You provide the code and a third party takes care of hosting that code on their server. The code runs only when triggered by an event, so you typically pay only for usage

### VMs in Depth
**Hypervisor** - is the software on a physical server that splits it into VMs
- Carves the server into slices and runs a separate OS in each
- Each slice is a VM and each slice does not know it is sharing; only sees one computer

## Rule One of the Cloud
1. You receive a public address right away
   - At home your machine has a private address that only works inside your network and nothing is forwarded to you unless you tell it to
   - In DigitalOcean, a droplet is the opposite. You are assigned a public IP right away and you cannot turn that off
   - Automated scanners around the internet will have probed it and if SSH is listening with a password, password cracking would start right away
   - **The first job**: lock things down
   - Start with zero inbound rules attached to every droplet
   - [How would a machine work with zero inbound rules?](https://github.com/JT-Gorman/Clouds-Against-Humanity-Project/blob/main/Networking.md#how-can-a-machine-with-zero-inbound-rules-still-work)
   
