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
