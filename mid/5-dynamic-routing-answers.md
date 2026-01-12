## 5.1. List all the elements of the dynamic IP routing process. Explain and describe their purposes.

The dynamic IP routing process consists of key elements: **routing protocols** (RIP, OSPF, BGP) that define rules for exchanging routing information, **routing information exchange** where routers share network reachability data with neighbors, **routing table (RIB)** that stores all learned routes with attributes, **routing algorithms** (Distance Vector, Link-State, Path Vector) that calculate optimal paths, and **forwarding table (FIB)** which is an optimized version for packet forwarding. Additional elements include **neighbor discovery** for establishing router relationships, **route selection** based on administrative distance and metrics, **route advertisement** to propagate routes through the network, **convergence** where all routers agree on topology after changes, and **route maintenance** for continuous monitoring and updating of routing information to ensure accuracy.

---

## 5.2. Classify dynamic IP routing protocols by their types and operating algorithms. Give examples and describe the differences between them.

Dynamic IP routing protocols are classified by **operating algorithm**: **Distance Vector** (RIP, IGRP) exchange distance and next-hop information with slow convergence, **Link-State** (OSPF, IS-IS) build complete topology maps using Dijkstra's algorithm with fast convergence, and **Path Vector** (BGP) exchange complete AS paths for inter-domain routing. By **scope**, protocols are **Interior Gateway Protocols (IGP)** like RIP and OSPF used within an AS, or **Exterior Gateway Protocols (EGP)** like BGP used between ASes. By **behavior**, **classful protocols** (RIPv1) don't include subnet masks and assume class boundaries, while **classless protocols** (RIPv2, OSPF, BGP) include masks and support VLSM/CIDR. Key differences: Distance Vector has partial topology knowledge and slow convergence, Link-State has complete topology and fast convergence but high resource usage, while Path Vector is policy-based and highly scalable for Internet routing.

---

## 5.3. Describe the main differences between RIP version 1 (RIPv1) and RIP version 2 (RIPv2) in terms of routing updates and network information they carry.

**RIPv1** uses **broadcast-based updates** (255.255.255.255) with **no authentication** and carries **classful routing information** without subnet masks, assuming standard class boundaries (/8, /16, /24) and providing no VLSM or CIDR support. **RIPv2** uses **multicast-based updates** (224.0.0.9) with **authentication support** (plain text or MD5) and carries **classless routing information** including subnet masks, enabling VLSM and CIDR support, plus additional fields like next-hop specification and route tags. The key differences are that RIPv1 is limited to classful addressing and broadcasts to all devices, while RIPv2 supports modern classless addressing, uses efficient multicast, and provides security features, making it suitable for modern networks.

---

## 5.4. Explain the OSPF algorithm for finding the shortest path. Describe the advantages and disadvantages of OSPF compared to RIPv2.

OSPF uses **Dijkstra's Shortest Path First (SPF) algorithm**: routers flood Link-State Advertisements (LSAs) to build a complete topology database, then each router runs Dijkstra's algorithm (starting with itself as root, iteratively adding nodes with lowest cost) to calculate shortest paths to all destinations, creating an SPF tree from which routes are derived. **Advantages of OSPF over RIPv2** include fast convergence (seconds vs 30+ seconds), no hop count limit (vs 15-hop maximum), bandwidth-based metrics (vs simple hop count), hierarchical area design for scalability, and built-in loop prevention. **Disadvantages** include higher complexity requiring careful area design, greater CPU/memory usage to maintain full topology databases, and more configuration overhead compared to RIPv2's simple setup.

---

## 5.5. Explain the concept of OSPF areas and describe the roles of different router types within an OSPF autonomous system. Specifically, define Internal Routers, Area Border Routers (ABRs), and Backbone Routers, and explain how they interact in the OSPF routing process. Why is Area 0 considered essential for OSPF operation?

**OSPF areas** are logical subdivisions that create a hierarchical structure, reducing LSDB size and enabling route summarization. **Internal Routers** have all interfaces in one area and maintain only that area's LSDB, **Area Border Routers (ABRs)** connect multiple areas (including Area 0) and generate Type 3 Summary LSAs to exchange routes between areas, and **Backbone Routers** have at least one interface in Area 0 and form the core infrastructure. **Area 0 is essential** because it serves as the central transit hub for all inter-area traffic (all areas must connect to it), prevents routing loops by enforcing a two-level hierarchy where inter-area traffic must traverse Area 0, and is required by the OSPF specification (RFC 2328) to enable scalable network design with route summarization at area boundaries.

---

## 5.6. Explain the difference between Source NAT (SNAT) and Destination NAT (DNAT). Provide a practical example of when each would be used in a network. In which network scenarios is Source NAT typically implemented? What are the benefits and limitations of using it?

**Source NAT (SNAT)** modifies the source IP address of outbound packets (private IP → public IP) to allow internal hosts to access external networks, while **Destination NAT (DNAT)** modifies the destination IP address of inbound packets (public IP → private IP) to allow external access to internal services. **Practical examples**: SNAT is used when 100 corporate workstations (192.168.1.0/24) share one public IP for Internet access, while DNAT is used when an internal web server (192.168.1.100) is accessed externally via a public IP (203.0.113.10). **SNAT is typically implemented** in Internet gateways (corporate/home networks), for IPv4 address conservation, security/privacy (hiding internal topology), and centralized traffic management. **Benefits** include address conservation, cost reduction, security through topology hiding, and centralized management, while **limitations** include broken end-to-end connectivity, application compatibility issues (FTP, SIP, P2P), performance overhead, troubleshooting complexity, port exhaustion in PAT, and complications with IPv6 transition.
