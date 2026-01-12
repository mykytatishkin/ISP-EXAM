## 7.1. What types of Autonomous Systems (AS) do you know? Describe each type and provide examples.

The main types of ASes are: **Stub AS** (single connection, no transit, e.g., small business networks), **Multihomed AS** (multiple connections for redundancy, no transit, e.g., large enterprise networks), and **Transit AS** (provides Internet connectivity to other ASes, e.g., Tier 1 ISPs like Lumen, Tier 2 ISPs). Additional types include: **Content Provider AS** (hosts services/content, e.g., AS15169 Google, AS2906 Netflix), **Enterprise AS** (corporate networks managing their own routing), **IXP AS** (Internet Exchange Points facilitating peering), and **Hybrid AS** (combines multiple functions). Each type has different BGP policies, routing table requirements, and operational characteristics based on their role in Internet connectivity.

---

## 7.2. What is the difference between eBGP and iBGP? Where do they operate in conjunction, and how does the Hot Potato routing rule work?

**eBGP (External BGP)** operates between routers in different Autonomous Systems, uses AS path information to prevent loops, and typically has a default administrative distance of 20, while **iBGP (Internal BGP)** operates between routers within the same AS, does not modify AS path (preventing AS path loops), and has a default administrative distance of 200. They operate in conjunction when an AS needs to distribute external routes learned via eBGP to all internal routers using iBGP, ensuring all routers in the AS have consistent routing information. **Hot Potato routing** is an iBGP rule where traffic is forwarded to the nearest eBGP exit point (shortest internal path) to exit the AS quickly, minimizing internal network resource usage by sending traffic to the closest border router rather than the best external path.

---

## 7.3. What functions does the BGP protocol perform? Explain the purpose of each function.

BGP performs several key functions: **Route advertisement** (exchanging network reachability information between ASes), **Path selection** (choosing the best route from multiple options using attributes like AS path, local preference, MED), **Loop prevention** (using AS path to detect and prevent routing loops), **Policy enforcement** (applying routing policies based on business relationships like customer, peer, provider), and **Route filtering** (controlling which routes are advertised or accepted). Additional functions include **Route aggregation** (summarizing multiple routes), **Route reflection** (scaling iBGP without full mesh), and **Route dampening** (suppressing unstable routes). The primary purpose is to provide a scalable, policy-based routing protocol for inter-domain routing across the global Internet.

---

## 7.4. List the main types of BGP attributes and explain the purpose and typical use case of each. In your answer, describe how these attributes influence route selection, propagation, and policy control within and between autonomous systems.

BGP attributes are classified as: **Well-known mandatory** (ORIGIN, AS_PATH, NEXT_HOP - must be present in all updates), **Well-known discretionary** (LOCAL_PREF, ATOMIC_AGGREGATE - recognized by all implementations), **Optional transitive** (AGGREGATOR, COMMUNITY - passed to other ASes), and **Optional non-transitive** (MED, ORIGINATOR_ID - not passed between ASes). **Purpose and use**: AS_PATH prevents loops and influences path selection (shorter preferred), LOCAL_PREF controls outbound traffic (higher preferred, iBGP only), MED influences inbound traffic from providers (lower preferred), NEXT_HOP identifies forwarding path, and COMMUNITY enables policy tagging. These attributes influence route selection through BGP's decision process, control propagation via filtering rules, and enable policy control by allowing ASes to prefer certain paths, filter routes, and implement traffic engineering based on business relationships.

---

## 7.5. Give a detailed explanation of one of the following BGP attributes: Local Preference, Multi-Exit Discriminator (MED), or Weight. In your answer, describe what the attribute is used for, how it influences BGP path selection, and in which scenarios it is typically applied.

**Local Preference (LOCAL_PREF)** is a well-known discretionary BGP attribute used within an AS (iBGP only) to influence outbound traffic path selection, with higher values preferred (default is 100, range 0-4294967295). It is set on routes received via eBGP and propagated to all iBGP peers within the AS, allowing network administrators to prefer certain exit points for specific destinations based on cost, performance, or policy. **Typical scenarios**: Preferring customer routes over peer routes (set higher LOCAL_PREF for customer routes), preferring routes through a specific provider for cost reasons, load balancing by setting different LOCAL_PREF values for different paths, and preferring routes through geographically closer exit points. LOCAL_PREF is evaluated early in BGP's path selection process (after weight, but before AS_PATH length), making it a powerful tool for outbound traffic engineering within an AS.

---

## 7.6. Explain what BGP policing is and describe in detail how it operates within BGP-based routing policies, including how routers apply limits or filters to control prefixes, enforce routing constraints, and prevent the propagation of unwanted or excessive route advertisements.

**BGP policing** is the practice of applying limits, filters, and constraints to BGP route advertisements to prevent route hijacking, control resource usage, enforce routing policies, and maintain network stability. **How it operates**: Routers apply **prefix filters** (route-maps, prefix-lists) to accept/reject specific prefixes based on length, origin AS, or other attributes, **rate limiting** to restrict the number of route updates per second, **maximum prefix limits** to cap the number of routes accepted from a peer, and **AS path filters** to reject routes with suspicious or unwanted AS paths. **Enforcement mechanisms** include: rejecting routes exceeding limits, logging violations, temporarily disabling BGP sessions for excessive advertisements, and using RPKI (Resource Public Key Infrastructure) to validate route origins. This prevents propagation of hijacked routes, DoS attacks via route flooding, and ensures routers don't accept more routes than they can handle, maintaining Internet routing stability and security.

---
