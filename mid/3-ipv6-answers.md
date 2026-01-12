## 3.1. Explain the extension headers of IPv6. Which extension header is processed by all nodes along its delivery path?

**IPv6 extension headers** are optional headers inserted between the IPv6 base header and upper-layer protocol header to provide additional functionality, using a chain structure (unlike IPv4's single variable-length header) for more efficient packet processing. Types include: Hop-by-Hop Options (0), Routing (43), Fragment (44), ESP (50), AH (51), Destination Options (60), and Mobility (135). The **Hop-by-Hop Options Header** (Next Header value 0) is the only extension header processed by every node along the delivery path, used for options requiring examination at each hop (e.g., Router Alert for RSVP/MLD, Jumbo Payload), while all other headers are processed only by destination or specific intermediate nodes.

---

## 3.2. Explain the differences between unicast, multicast, and anycast IPv6 addressing.

**Unicast** addresses (e.g., 2001:db8::1) identify a single interface for one-to-one communication, including Global Unicast (2000::/3), Link-Local (fe80::/10), Unique Local (fc00::/7), and Loopback (::1). **Multicast** addresses (ff00::/8 format: ff[flags][scope][group ID]) identify groups of interfaces for one-to-many communication where hosts must explicitly join groups (e.g., ff02::1 for all nodes on local link). **Anycast** addresses use unicast format but identify multiple interfaces, with packets delivered to the "nearest" one based on routing metrics for one-to-nearest communication (e.g., multiple DNS servers sharing one anycast address, queries routed to nearest). Key difference: unicast = one-to-one, multicast = one-to-many (all members), anycast = one-to-nearest (from group).

---

## 3.3. Please provide the compressed form of the following IPv6 address: 2001:db80:0000:0000:0056:abcd:0000:1234. What are the rules for IPv6 address compression?

**Compressed form:** `2001:db80::56:abcd:0:1234`. **Rules for IPv6 compression**: (1) **Leading zeros removal** - omit leading zeros within each 16-bit hextet (0056 → 56, 0000 → 0), (2) **Zero compression (::)** - replace one or more consecutive zero groups with `::` (can only be done once per address to avoid ambiguity), (3) **Combined compression** - use both rules together. **Step-by-step**: Remove leading zeros → `2001:db80:0:0:56:abcd:0:1234`, then replace longest zero sequence (`0:0`) with `::` → `2001:db80::56:abcd:0:1234`.

---

## 3.4. How are IPv6 addresses structured and allocated across different regions and organizations? Explain the concept of global routing prefixes.

IPv6 addresses are 128 bits divided into **Network Prefix (64 bits)** for routing and **Interface Identifier (64 bits)** for the host. **Allocation hierarchy**: IANA allocates large blocks (2000::/3 for global unicast) to **Regional Internet Registries (RIRs)** - ARIN, RIPE NCC, APNIC, LACNIC, AfriNIC, which distribute /32 or /48 prefixes to ISPs, and ISPs allocate /48 prefixes to organizations. The **global routing prefix** is the network portion identifying a specific organization/ISP network used for Internet routing, with typical structure: first 48 bits = global routing prefix (assigned by ISP/RIR), next 16 bits = subnet ID (organization's internal subnets), last 64 bits = interface identifier. **Example**: ISP `2001:db8::/32` → Organization `2001:db8:1234::/48` → Subnet `2001:db8:1234:5678::/64` → Host `2001:db8:1234:5678::1`, enabling hierarchical routing and route aggregation.

---

## 3.5. What is the purpose of IPv6 link-local addresses, and in which situations are they used? How are they identified within a network?

Link-local addresses are automatically configured IPv6 addresses used for communication within a single network segment (link), **not routable** beyond the local link, used for Neighbor Discovery Protocol (NDP - replaces ARP), router discovery, Stateless Address Autoconfiguration (SLAAC), routing protocols (OSPFv3, RIPng), fallback communication when global addresses fail, and next-hop determination in routing tables. They are identified by the **prefix `fe80::/10`** (all start with `fe80::`), with format `fe80::[interface identifier]` where the 64-bit identifier is derived from EUI-64 (based on MAC address) or random (privacy extensions). Link-local addresses are automatically configured on every IPv6-enabled interface, limited to the local link scope, always present even with global addresses, and used as source addresses for NDP messages.

---

## 3.6. What is IPv6 multicast, and how is it used in networks? Provide examples of typical applications or services that utilize IPv6 multicast addressing.

IPv6 multicast is a one-to-many communication method where a single packet is delivered to multiple destinations in a multicast group, requiring hosts to explicitly join groups (unlike broadcast which doesn't exist in IPv6), making it more efficient and scalable. **How it works**: Multicast addresses use format `ff[flags][scope][group ID]` starting with `ff` (prefix `ff00::/8`), hosts join groups using MLD (Multicast Listener Discovery), and routers use MLD to discover listeners. **Typical applications**: NDP (ff02::1 all nodes, ff02::2 all routers), routing protocols (OSPFv3 ff02::5/6, RIPng ff02::9), service discovery (mDNS ff02::fb), media streaming (IPTV, video conferencing), data distribution (software updates, stock feeds), gaming (multiplayer state updates), and network management (monitoring, SNMP traps). Advantages include efficient bandwidth usage, scalability, reduced congestion, and support for source-specific multicast (SSM).
