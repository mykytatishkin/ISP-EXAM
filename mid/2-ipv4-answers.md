## 2.1. Please explain Differentiated Services Code Point (DSCP). What are the main differences between DSCP and Type of Service (TOS)? What is the code for Expedited Forwarding?

**Differentiated Services Code Point (DSCP)** is a 6-bit field in the IPv4 header (bits 0-5 of the ToS/DS byte) used to classify and prioritize network traffic for QoS purposes, enabling routers to apply different forwarding behaviors based on DSCP values. **Main differences**: TOS used the entire 8-bit byte with limited granularity (8 precedence levels) and was rarely implemented consistently, while DSCP uses 6 bits (leaving 2 for ECN) providing 64 possible values for more sophisticated QoS policies and is part of the standardized DiffServ architecture (RFC 2474). The DSCP code for **Expedited Forwarding (EF)** is **101110** (binary), **46** (decimal), or **0x2E** (hex), defined in RFC 3246 for low-latency, low-jitter traffic like voice and video.

---

## 2.2. Explain the differences between unicast, broadcast, and multicast addressing. How is a multicast IP address mapped to a MAC address?

**Unicast** addresses identify a single interface for one-to-one communication (e.g., 192.168.1.100), **broadcast** addresses (255.255.255.255 or directed broadcast like 192.168.1.255) represent all hosts on a network segment for one-to-all communication using MAC FF:FF:FF:FF:FF:FF, and **multicast** addresses (224.0.0.0-239.255.255.255) identify groups of interfaces for one-to-many communication. **Multicast IP to MAC mapping**: Take the lower 23 bits of the IPv4 multicast address, map to Ethernet MAC using IANA-assigned OUI **01-00-5E** as the first 24 bits, then copy the 23 bits (e.g., 224.0.1.1 → 01-00-5E-00-01-01). Since only 23 bits are mapped, there's a 32:1 collision ratio requiring IP-layer filtering.

---

## 2.3. Explain IPv4 fragmentation in detail. Why is it necessary, and what changes occur in the IP header during fragmentation and reassembly? Provide an example of how a packet is split across a network.

IPv4 fragmentation is necessary when a packet exceeds the MTU of a network link (e.g., Ethernet 1500 bytes, some WAN links 576 bytes), requiring routers to split packets into smaller fragments. **IP header changes**: All fragments share the same **Identification** field, the **More Fragments (MF)** flag is set to 1 for all except the last fragment (MF=0), and **Fragment Offset** indicates the fragment's position in 8-byte units; fragments are reassembled at the destination using Source IP + Destination IP + Protocol + Identification. **Example**: A 4000-byte packet with 1500-byte MTU becomes Fragment 1 (1492 bytes, MF=1, offset 0), Fragment 2 (1492 bytes, MF=1, offset 184), and Fragment 3 (1056 bytes, MF=0, offset 368).

---

## 2.4. Show the calculations for the network address and broadcast address of the IP address 10.10.0.8/28. Please provide the calculations in binary format.

**Given:** 10.10.0.8/28 = 00001010.00001010.00000000.00001000 (binary), subnet mask = 11111111.11111111.11111111.11110000. **Network address calculation** (AND operation): 00001010.00001010.00000000.00001000 AND 11111111.11111111.11111111.11110000 = 00001010.00001010.00000000.00000000 = 10.10.0.0/28. **Broadcast address calculation** (set host bits to 1): 00001010.00001010.00000000.00000000 OR 00000000.00000000.00000000.00001111 = 00001010.00001010.00000000.00001111 = 10.10.0.15/28. Host range: 10.10.0.1 to 10.10.0.14 (14 usable addresses).

---

## 2.5. What is Variable-length subnet masking (VLSM), and how is it used to optimize IP address allocation in a network?

**Variable-length subnet masking (VLSM)** allows different subnets within the same network to have different subnet mask lengths, unlike FLSM where all subnets are the same size, enabling more efficient address space use by creating subnets of varying sizes based on actual requirements. VLSM optimizes allocation by reducing address waste (allocating exactly needed addresses per subnet), supporting hierarchical addressing (a /24 can be divided into /25, /26, /27, /28 subnets), and allowing scalable growth without renumbering. **Example**: 192.168.1.0/24 can be allocated as: 192.168.1.0/26 (large office, 64 addresses), 192.168.1.64/25 (medium office, 128 addresses), 192.168.1.192/27 (small office, 32 addresses), and 192.168.1.224/30 (WAN link, 4 addresses), efficiently using the entire address space.

---

## 2.6. Explain the relationship between network address, broadcast address, and host IP addresses in IPv4. How are they determined within a subnet?

The **network address** (first address, all host bits = 0) identifies the subnet and cannot be assigned to hosts, the **broadcast address** (last address, all host bits = 1) is used to send packets to all hosts and also cannot be assigned, and **host IP addresses** (all addresses between network and broadcast) can be assigned to interfaces with usable addresses = 2^n - 2 (where n = host bits). **How determined**: (1) Identify subnet mask to determine network/host bits, (2) Calculate network address using bitwise AND between IP and subnet mask, (3) Calculate broadcast by setting all host bits to 1, (4) Host range = network address + 1 to broadcast address - 1. **Example**: 192.168.1.100/26 → Network: 192.168.1.64, Broadcast: 192.168.1.127, Host range: 192.168.1.65-192.168.1.126 (62 usable addresses).
