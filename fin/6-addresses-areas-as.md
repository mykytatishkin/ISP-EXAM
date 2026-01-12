## 6.1. What is the difference between Interdomain and Intradomain routing? Give examples with protocols, and addressing description.

**Intradomain routing** (also called Interior Gateway Protocol - IGP) operates within a single Autonomous System (AS) and uses protocols like OSPF, IS-IS, EIGRP, or RIP to exchange routing information within an organization's network using private or public IP addresses. **Interdomain routing** (also called Exterior Gateway Protocol - EGP) operates between different Autonomous Systems and uses BGP (Border Gateway Protocol) to exchange routing information between ISPs and organizations, handling public IP address prefixes and AS paths. The key difference is scope: intradomain focuses on optimal path selection within one AS, while interdomain focuses on policy-based routing and connectivity between multiple ASes across the Internet.

---

## 6.2. Describe what is Autonomous System. Give the detail description of the AS relationships with LIR, RIR, IANA.

An **Autonomous System (AS)** is a collection of IP networks and routers under the control of a single organization that presents a common routing policy to the Internet, identified by a unique Autonomous System Number (ASN). **IANA (Internet Assigned Numbers Authority)** allocates ASN blocks to **Regional Internet Registries (RIRs)** - ARIN, RIPE NCC, APNIC, LACNIC, and AfriNIC - which then allocate ASNs to **Local Internet Registries (LIRs)** such as ISPs and large organizations. LIRs receive ASNs from their regional RIR, use them to identify their networks in BGP routing, and must maintain accurate registration information with the RIR to ensure global routing stability and uniqueness.

---

## 6.3. What is ASN registration, and how does it help maintain the stability and uniqueness of global ASN.

**ASN registration** is the process of obtaining and registering an Autonomous System Number (ASN) from a Regional Internet Registry (RIR), which involves submitting organizational information, technical requirements, and maintaining accurate contact details in the RIR database. This registration ensures **uniqueness** by preventing duplicate ASN assignments globally and ensures **stability** by providing a centralized registry that BGP routers can reference to validate AS paths, prevent routing hijacking, and maintain accurate Internet routing tables. The registration system allows network operators to coordinate, resolve conflicts, and ensures that each ASN is globally unique and properly documented for Internet routing operations.

---

## 6.4. Compare Stub AS, Multihomed AS, and Transit AS. What operational differences do they have?

A **Stub AS** connects to only one upstream provider and does not provide transit to other ASes, typically used by small organizations or single-homed customers. A **Multihomed AS** connects to multiple upstream providers for redundancy and load balancing but still does not provide transit services to other ASes, improving reliability and performance. A **Transit AS** provides connectivity services to other ASes, carrying traffic between its customers and the rest of the Internet, typically operated by ISPs that sell Internet connectivity. **Operational differences**: Stub ASes have simple routing (single default route), Multihomed ASes manage multiple BGP sessions and route selection, while Transit ASes must maintain full Internet routing tables, implement complex routing policies, and handle traffic from multiple customer ASes.

---

## 6.5. What are the main categories of autonomous systems (AS)? Briefly describe each type.

The main categories of ASes are: **Stub AS** (single connection, no transit, e.g., small businesses), **Multihomed AS** (multiple connections for redundancy, no transit, e.g., large enterprises), and **Transit AS** (provides Internet connectivity to other ASes, e.g., ISPs). Additionally, ASes can be classified by function: **Content Provider AS** (hosts content/services, e.g., Google, Netflix), **Enterprise AS** (corporate networks), **ISP AS** (provides Internet services), and **Exchange Point AS** (facilitates peering at IXPs). Each type has different BGP policies, routing table sizes, and operational requirements based on their role in the Internet ecosystem.

---

## 6.6. What is difference between Transit and Peering AS interconnection? When the financial settlement is involved and when traffic ratio? Why?

**Transit** is a paid service where one AS (customer) pays another AS (provider) for Internet connectivity, allowing the customer to reach the entire Internet through the provider's network, with the provider maintaining full routing tables and carrying all customer traffic. **Peering** is a mutual interconnection where two ASes exchange traffic directly, typically settlement-free (no payment) when traffic ratios are roughly balanced, but may involve financial settlement (paid peering) when traffic is significantly imbalanced. **Financial settlement** is involved in transit (customer always pays provider) and in paid peering (when traffic ratio is unbalanced, the AS sending more traffic may pay), while **settlement-free peering** occurs when traffic ratios are roughly equal (typically 2:1 or better), as both parties benefit equally from the exchange.

---
