# 🌐 VPC — Networking Mental Models for Secure Cloud Architecture

Imagine AWS gives you land to build your own private city.

That city is completely isolated from other cities.

That is your VPC.

---

# **Virtual**

It’s not physical hardware that you own.

It’s software-defined networking running inside AWS data centers.

You don’t see cables or switches — AWS abstracts that away.

# **Private**

It is logically isolated from other AWS customers.

Even though many customers share the same physical infrastructure:

👉 Your VPC is completely separated at the network level.

Other VPCs cannot see or access yours unless you explicitly connect them.

# **Cloud**

It runs inside AWS’s global cloud infrastructure.

You don’t manage physical networking equipment — AWS does.

--- 

**A VPC is:**

Your own private network inside AWS.

You control:

- IP address range (CIDR)
- Subnets
- Route tables
- Internet access
- VPN connections
- Security rules

--- 

🧠 Why AWS Created VPC?

To understand this, we need to go back in time.

🕰️ Before VPC: EC2 Classic

Originally, EC2 instances ran in a shared network space.

You did not control:
- IP ranges
- Subnets
- Route tables
- Network isolation
- It was simpler — but limited.

🚨 The Problems

As companies moved serious workloads to AWS, they needed:
- Isolation (like on-prem networks)
- Custom IP ranges
- Private subnets
- VPN to data centers
- Compliance control
- Fine-grained routing
- EC2 Classic couldn’t provide that.

🏗️ The Solution: VPC

AWS created VPC to give customers:

👉 Their own private network inside AWS
👉 Full control over networking
👉 Enterprise-grade architecture

🧠 What VPC Enables

With VPC, you can:
- Define your own IP space
- Create public and private subnets
- Connect to on-prem via VPN or Direct Connect
- Build multi-tier architectures
- Control routing and isolation

VPC exists because:

Enterprises needed AWS to behave like their data center.

Without VPC, AWS would not scale for enterprise adoption.

--- 
## 🏗️ Standard Production Pattern (3-Tier, Multi-AZ)

> Internet
>
> ↓
> 
> ALB - Public Subnet (AZ-A / AZ-B) 
>
> ↓
> 
> App Layer - Private Subnets (AZ-A / AZ-B)
>
> ↓
>
> Database - Isolated Subnets (No IGW route)


Outbound updates:
Private Subnet → NAT (per AZ) → IGW

Result:
- No public compute
- No public database
- High availability across AZs
- Controlled ingress & egress

--- 

## ✅ Production Networking Patterns

- Public subnet should contain only load balancers (not workloads)
- Databases should never have a route to IGW
- NAT deployed per AZ for HA
- Avoid SSH from internet → prefer SSM Session Manager
- Separate accounts for prod vs non-prod (network isolation boundary)

---

# 🏙️ The City (VPC)

A VPC is your own private city inside AWS.

- You choose the city size (CIDR block)
- You design the roads (route tables)
- You decide which areas are public or private
- You control who enters and exits

No one else can see inside your city unless you allow it.

---

# 🗺️ The Land Size (CIDR)

When you create your city, you define its size.

This is the CIDR block.

Example:
10.0.0.0/16 = a large city with many available addresses.

Important:
- It must not overlap with other cities (corporate networks or other VPCs)
- AWS reserves 5 IPs in every neighborhood (subnet)

Think of those as:
- City administration addresses

--- 
**CIDR stands for:**

- Classless Inter-Domain Routing

In AWS terms:

> A CIDR block is a defined range of IP addresses.

---

Before building your VPC, you must choose:

- How big your city is = That size is your CIDR block.

---

## 📍 Example
> 10.0.0.0/16


This means:

- Your network starts at `10.0.0.0`
- It has space for **65,536 IP addresses**

---

## What Does `/16` Mean?

The number after the slash tells you:

> How many bits are fixed for the network portion of the IP address.

### Key Rule:

- The **smaller** the number → the **larger** the network  
- The **larger** the number → the **smaller** the network  

---

## 📊 Common CIDR Sizes

| CIDR | Total IPs |
|------|----------|
| /16  | 65,536   |
| /24  | 256      |
| /28  | 16       |

---

## 🧠 Think of It Like This

- `/16` = Large city  
- `/24` = Neighborhood  
- `/28` = Small apartment building  

---

# Why CIDR Is Important in AWS

CIDR determines:

- How many IP addresses your VPC can have  
- How many subnets you can create  
- Whether you can peer with other VPCs  
- Whether you can connect to on-premises networks  

---

# 🚨 Critical Rule

CIDR blocks must **NOT overlap** when using:

- VPC Peering  
- Transit Gateway  
- VPN  
- Direct Connect  

If CIDR ranges overlap:

👉 The connection will fail.

---

# Why AWS Uses Private CIDR Ranges

Inside a VPC, you must use private IP ranges:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Because:

👉 A VPC simulates a private data center network.

---

# Why AWS Reserves 5 IPs Per Subnet

In every subnet, AWS reserves 5 IP addresses:

1. Network address  
2. VPC router  
3. DNS server  
4. Reserved for future use  
5. Broadcast address  

So a `/28` subnet (16 total IPs) gives you:

👉 **11 usable IP addresses**

---

# 🧠 Big Picture

CIDR is important because:

> It defines the size and shape of your network.

If you choose too small:
- You run out of IPs  

If you choose overlapping ranges:
- You cannot connect networks  

If you design poorly:
- Scaling becomes painful  

---

## 🔑 One-Line Definition

> A CIDR block defines the IP address range and size of your VPC or subnet.

---

# 🧮 How CIDR Works (Visual Binary Explanation)

To truly understand CIDR, you need to understand one thing:

An IP address is just a 32-bit binary number.

---

# 🧠 Step 1 — IP Addresses Are Binary

An IPv4 address looks like this: 
> 10.0.0.0

But in binary, it looks like this: 
> 00001010.00000000.00000000.00000000


Each section (octet) has 8 bits.

Total bits in IPv4:

8 + 8 + 8 + 8 = 32 bits

---

# 🧠 Step 2 — What the `/16` Means

Example: 10.0.0.0/16


The `/16` means:

👉 The first **16 bits are fixed (network bits)**  
👉 The remaining **16 bits are flexible (host bits)**  

---

## 🔍 Visual Breakdown

Binary view:
Network Bits (16) Host Bits (16)

> 00001010.00000000 | 00000000.00000000

Left side (16 bits) → Defines the network  
Right side (16 bits) → Used for assigning IP addresses  

---

# 🧮 Step 3 — Why `/16` = 65,536 IPs

If 16 bits are flexible:

Each bit can be:
- 0
- 1

So number of combinations:

2^16 = 65,536

That’s how we get 65,536 IP addresses.

---

# 🧠 Smaller Example — `/24`

Example: 10.0.1.0/24

Binary:
Network Bits (24) Host Bits (8)

> 00001010.00000000.00000001 | 00000000

Now only 8 bits are flexible.

Number of combinations:

2^8 = 256 IP addresses

---

# 🧠 Even Smaller — `/28`

Example: 10.0.1.0/28

Binary:
Network Bits (28) Host Bits (4)

> 00001010.00000000.00000001.0000 | 0000


Only 4 bits flexible:

2^4 = 16 IP addresses

---

# 🧠 The Core Rule

CIDR determines:
Total IPs = 2^(32 - prefix)


Example:

- /16 → 2^(32-16) = 2^16 = 65,536  
- /24 → 2^(32-24) = 2^8 = 256  
- /28 → 2^(32-28) = 2^4 = 16  

---

# 🏙️ Think of It Visually

/16 = Big city (many addresses)

/24 = Neighborhood

/28 = Small building


The larger the prefix:
👉 The smaller the available host space.

The smaller the prefix:
👉 The larger the available host space.

---

# 🚨 Why This Matters in AWS

Because:

- You cannot resize a VPC CIDR easily
- You cannot peer overlapping CIDRs
- You must plan IP space carefully
- Running out of IPs breaks scaling

---

# 🔑 Final Insight

CIDR is simply:

> Dividing 32 bits into two parts:
> Network portion + Host portion

The slash number tells you where that division happens.

--- 

# 🏘️ Neighborhoods (Subnets)

Inside your city, you divide land into neighborhoods.

Each neighborhood is a subnet.

Some neighborhoods:
- Are connected to highways (public)
- Others are hidden inside (private)

---

## 🟢 Public Subnet

A neighborhood is public if:
👉 It has a road to the Internet Gateway

---

## 🔵 Private Subnet

A neighborhood is private if:
👉 It does NOT have a road to the Internet Gateway

---

# 🛣️ Roads (Route Tables)

Every neighborhood needs a road map.

That is the route table.

The route table decides:
- Where traffic goes
- Whether it goes to the internet
- Or stays inside the city

Important:
- One subnet → one route table
- Multiple subnets can share one route table
- Longest prefix match determines direction

---

# 🌉 The Internet Highway (Internet Gateway - IGW)

The Internet Gateway is the highway connecting your city to the outside world.

Important facts:
- One per VPC
- Must be attached
- Route table must point to it
- Scales automatically
- Unlimited bandwidth

Without updating route tables:
👉 The highway exists but nobody can reach it

---

# 🚪 Public Access Requirements

For someone outside to enter a building (EC2 in public subnet):

You need:
1. Internet Gateway attached
2. Route table pointing to IGW
3. Public or Elastic IP
4. Security Group allowing traffic

Miss one step → no access

---

# 🚚 Private Neighborhoods Want Internet (NAT)

Private neighborhoods cannot talk directly to the internet.

But sometimes they need to download updates.

Solution:
They send traffic to a middle building called NAT.

---

## 🧱 NAT Gateway (Modern)

- Lives in public subnet
- Has Elastic IP
- Sends traffic to IGW
- One-way only (outbound)
- No inbound allowed
- Must deploy one per AZ for HA

Think of NAT as:
A secure mail forwarding office.

Private house → NAT → Internet  
Internet cannot directly return to private house.

---

## 🛠️ NAT Instance (Legacy)

Same idea, but you manage it yourself.

- You patch it
- You scale it
- You handle failures

More flexible, higher operational overhead.

---

# 🧱 City Walls (Security)

There are TWO layers of security.

---

## 🛡️ Security Groups (Building Guards)

Security Group = security guard for each building (EC2).

- Stateful
- If inbound allowed → return traffic auto allowed
- All rules combined (UNION)

Think:
Building-level firewall.

---

## 🚧 Network ACL (City Border Control)

NACL = border control for neighborhood.

- Stateless
- Must allow inbound AND outbound
- Rules evaluated in order
- Lower number = higher priority
- New custom NACL denies everything

Think:
Neighborhood checkpoint.

---

# 🔍 Flow Logs (City Cameras)

VPC Flow Logs are surveillance cameras.

They record:
- Source IP
- Destination IP
- Ports
- Allow or deny

Used for:
- Debugging
- Security monitoring
- Analytics

---

# 🌉 Connecting Two Cities (VPC Peering)

Two cities want to talk privately.

They build a private bridge.

Rules:
- No overlapping CIDR
- Must update route tables on both sides
- No transitive routing

If City A connects to City B
And City B connects to City C
City A cannot talk to City C automatically

---

# 🌟 Many Cities? (Transit Gateway)

Instead of many bridges everywhere:

Build a central super-hub.

Transit Gateway = central airport hub.

- Connects many VPCs
- Connects VPN
- Connects Direct Connect
- Supports transitive routing
- Regional

Much simpler for large networks.

---

# 🌐 Connecting to On-Premises

## 🛡️ VPN (Virtual Private Gateway)

Secure encrypted tunnel over the internet.

AWS side:
Virtual Private Gateway

Customer side:
Customer Gateway

Think:
Encrypted underground tunnel.

---

## 🏗️ Direct Connect

Private dedicated fiber connection.

- Faster
- Predictable
- Not encrypted by default
- Expensive
- Long setup time

Think:
Private highway built just for you.

For encryption:
DX + VPN

---

# 🏢 Private Access to AWS Services (VPC Endpoints)

Sometimes your city wants to talk to AWS services without using the public highway.

Example:
S3

Solution:
Private road inside AWS network.

---

## 🚪 Gateway Endpoint

For:
- S3
- DynamoDB

Uses route table entry.

---

## 🔌 Interface Endpoint

For most other services.

Creates:
- ENI inside subnet
- Private IP
- Uses PrivateLink

---

# 🧭 Bastion Host

A small public building used to access private buildings.

Internet → Bastion → Private EC2

Must be tightly secured.

---

# 🌎 IPv6 Twist (Egress Only IGW)

In IPv6:
All addresses are public.

Egress-only IGW allows:
- Outbound internet
- Blocks inbound

Mimics private behavior.

---

# 🧠 The Full Story

Someone tries to access something:

1. Traffic enters the city
2. Route table decides direction
3. Security layers check traffic
4. May go to IGW / NAT / Endpoint / VPN / DX
5. Allowed or denied

---

# 🔑 Final Insight

A VPC is your private city.

You control:
- Size (CIDR)
- Neighborhoods (subnets)
- Roads (route tables)
- Highways (IGW, NAT)
- Security (SG, NACL)
- External connections (Peering, TGW, VPN, DX)

If networking feels complex:

Just ask:
👉 Which road is traffic taking?
👉 Which security layer is blocking it?
👉 Is it public or private?

--- 

🚨 1. “Public Subnet” Misunderstanding

❌ Myth:
A subnet is public because instances have public IPs.

✅ Reality:
A subnet is public only if its route table has a route to an Internet Gateway (IGW).

Public IP alone does nothing without:

- IGW attached
- Route table entry

🚨 2. NAT Allows Inbound Traffic

❌ Myth:
NAT Gateway allows internet traffic into private instances.

✅ Reality:
NAT allows outbound only.

Internet → Private subnet ❌
Private subnet → Internet ✅

🚨 3. Security Group vs NACL Confusion

| Feature          | Security Group     | NACL                          |
| ---------------- | ------------------ | ----------------------------- |
| Level            | Instance           | Subnet                        |
| Stateful         | Yes                | No                            |
| Rule evaluation  | All rules combined | Ordered (lowest number first) |
| Default behavior | Deny inbound       | Default NACL allows all       |


🚨 4. “Why can’t I SSH?”

Checklist:

- Does instance have public IP?
- Is subnet public?
- Is IGW attached?
- Is route table correct?
- Is security group allowing port 22?
- Is NACL allowing ephemeral ports?

🚨 5. Peering is NOT Transitive

If:

VPC A peers with B

VPC B peers with C

A cannot talk to C automatically.


🚨 6. Overlapping CIDR

You cannot:

Peer VPCs with overlapping CIDRs

Connect via VPN/DX with overlapping CIDRs


🚨 7. Default VPC Confusion

Default VPC:

- Has IGW attached
- Public subnets by default
- Auto-assign public IP enabled

Custom VPC:

- No subnets created
- No IGW attached
- No automatic public IP


🚨 8. Route Tables Control Everything

If traffic fails:

It is almost always:

👉 Route table issue

Common traps:

- Forgot 0.0.0.0/0 route
- Wrong target (IGW vs NAT)
- Missing return route

🚨 9. NAT Gateway HA Myth

❌ Myth:
NAT Gateway is automatically multi-AZ.

✅ Reality:
NAT Gateway is AZ-specific.

You must deploy one per AZ for HA.

🚨 10. IGW Alone Gives Internet

❌ Myth:
Attach IGW → internet works.

✅ Reality:
You also need:

- Public IP
- Route table entry
- SG/NACL rules


---