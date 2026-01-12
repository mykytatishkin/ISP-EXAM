## 4.1. What is the difference between static and dynamic IP routing? List the main components of static IP routing. How are the records in the IP routing table (RDB) modified in the case of static IP routing?

**Static routing** uses manually configured routes that remain unchanged unless an administrator modifies them, while **dynamic routing** automatically updates routing tables using routing protocols (e.g., OSPF, BGP) that exchange network topology information. The main components of static IP routing include: the routing table (RDB - Routing Database), network interfaces, next-hop gateways, and route metrics/costs. In static routing, RDB records are modified manually by network administrators through configuration commands (e.g., `ip route` on Cisco, `route add` on Linux), and these changes persist until explicitly altered or removed.

---

## 4.2. What is the difference between a source IP route and a destination IP route? What are the rules for processing RDB (routing database) records during the IP routing process?

A **destination IP route** (standard routing) determines the next hop based on the destination IP address in the packet header, while a **source IP route** uses the source IP address to select the routing path, allowing traffic from specific sources to take different routes. During IP routing, the router processes RDB records by: (1) matching the destination IP address against routing table entries using longest prefix match (most specific route wins), (2) checking route metrics for multiple matches, (3) forwarding the packet to the next-hop gateway or directly to the destination if on the same network, and (4) dropping the packet if no matching route is found.

---

## 4.3. Local networks 172.16.0.0/24, 172.16.1.0/24, and 172.16.2.0/24 are connected to the router. Write RDP filter rules that are simplified and cover only the listed networks. Explain and justify your choice.

Simplified RDP (Routing Database) filter rules can use a single aggregated route: **172.16.0.0/22** which covers all three /24 networks (172.16.0.0-172.16.3.255). This aggregation reduces routing table size from three entries to one, as /22 encompasses 172.16.0.0/24, 172.16.1.0/24, 172.16.2.0/24, and 172.16.3.0/24. Alternatively, if only these exact three networks are needed, three separate /24 routes can be used: `172.16.0.0/24`, `172.16.1.0/24`, and `172.16.2.0/24` for precise control, though this requires more table entries.

---

## 4.4. What is the main purpose of ICMP messages on the Internet? What types of ICMP messages exist? Provide at least one example of how an ICMP message works.

The main purpose of **ICMP (Internet Control Message Protocol)** messages is to provide error reporting, diagnostic information, and network management functions between network devices. ICMP message types include: **Error messages** (Destination Unreachable, Time Exceeded, Parameter Problem, Source Quench), **Informational messages** (Echo Request/Reply used by ping), **Redirect messages**, and **Router Discovery messages**. For example, when a router cannot deliver a packet (e.g., destination network unreachable), it sends an ICMP "Destination Unreachable" message back to the source host, allowing the sender to know the packet delivery failed and why.

---

## 4.5. Explain the operating principle of ICMPv4 "Time Exceeded" messages. Additionally, describe how these ICMP messages are used by the traceroute command to determine the path packets take across the Internet.

**ICMPv4 "Time Exceeded" messages** are generated when a packet's Time-To-Live (TTL) field reaches zero, indicating the packet has exceeded its maximum hop count and cannot be forwarded further. The traceroute command exploits this by sending packets with incrementally increasing TTL values (starting at 1), causing each router along the path to decrement the TTL to zero and return a "Time Exceeded" message, which reveals the router's IP address and allows traceroute to map the complete network path from source to destination.

---

## 4.6. Explain the purpose and operating principle of the ICMPv4 Redirect Algorithm. Under what conditions does a router send an ICMP Redirect message, and how does the host use this information to update its routing table?

The **ICMPv4 Redirect Algorithm** optimizes routing by informing hosts of a better next-hop gateway for a specific destination, reducing unnecessary routing hops. A router sends an ICMP Redirect message when: (1) a packet arrives on an interface that is also the best route to the destination, (2) the destination is on the same subnet as the source, and (3) the router knows a more direct path exists. Upon receiving the redirect, the host updates its routing table to use the suggested gateway for that specific destination, improving routing efficiency for subsequent packets to that destination.
