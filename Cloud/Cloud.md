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

## Rules the Cloud
1. You receive a public address right away
   - At home your machine has a private address that only works inside your network and nothing is forwarded to you unless you tell it to
   - In DigitalOcean, a droplet is the opposite. You are assigned a public IP right away and you cannot turn that off
   - Automated scanners around the internet will have probed it and if SSH is listening with a password, password cracking would start right away
   - **The first job**: lock things down
   - Start with zero inbound rules attached to every droplet
   - [How would a machine work with zero inbound rules?](https://github.com/JT-Gorman/Clouds-Against-Humanity-Project/blob/main/Networking.md#how-can-a-machine-with-zero-inbound-rules-still-work)
     
2. Can't Be Touched
   - Remember that everything in the cloud is virtualized, meaning there is no physical keyboard, monitor, or power button you can use
   - If you get locked out, you are locked out
   - Providers have a web console but for this project it is turned off
   - The only way back in is to destroy the machine and rebuild from code, called "Stateless"

3. Billed by the Hour
   - A homelab will cost you electricity
   - A droplet/VM costs you money every hour it runs

4. Regions and Datacenters
   - Providers hosts VMs in regions
   - Regions hosts data centers which store the VMs
   - Example: nyc3 - a NY datacenter
   - Regions are chosen based on latency, price, and which sizes are offered there

5. Everything you do is done with an API
   - Every action done in the cloud is an API call
   - API call: a request to the provider's web service, authenticated with a token
   - The web console is just a front end that allows you to make those calls in
   - Why is this important?
     1. Since everything is a API call, everything can be written down as code and run by a program - Infrastructure as Code (IaC)
     2. A token is the most important thing in your environment. Specifically, a user with a write-capable token. A write capable token allows a user to delete every machine or create as many machines as they want

### Defining Responsibility

| The Provider | You |
| ------------------------------------|------------------------------------|
|The physical aspects - the building, power, cooling, physical security | What ports your firewall opens | 
| The servers and hypervisor | The OS updates on your VMs |
| Keeping tenants separated | Permissions - who can do what and how |
| The network between datacenters | Secret management |
| API and console security | Account security - password, MFA, and tokens |

















