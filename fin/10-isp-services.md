## 10.1. Identify and describe the main service classification categories used by Internet Service Providers (ISPs). Additionally, list the essential technological services that an ISP must provide to ensure proper network operation.

**Service classification categories**: **Residential services** (home Internet access with various speed tiers), **Business services** (dedicated connections, SLAs, higher reliability), **Wholesale services** (selling capacity to other ISPs), **Content delivery services** (CDN, hosting), and **Managed services** (VPN, cloud services, security). **Essential technological services**: **IP address allocation** (DHCP, static IPs), **DNS resolution** (recursive and authoritative DNS servers), **Network time synchronization** (NTP servers), **Email services** (SMTP, IMAP, POP3), **Routing and connectivity** (BGP, routing tables), **Network management** (SNMP, monitoring), and **Security services** (firewall, DDoS protection, intrusion detection). These services ensure customers can access the Internet, resolve domain names, maintain accurate time, and that the ISP network operates reliably and securely.

---

## 10.2. Explain main goals of Domain Name System. What is the difference between recursive and iterative queries in the DNS operation?

**Main goals of DNS**: **Name resolution** (translate human-readable domain names like www.example.com to IP addresses like 192.0.2.1), **Distributed architecture** (hierarchical system with root, TLD, and authoritative servers for scalability and reliability), **Caching** (reduce query load and improve response times), and **Redundancy** (multiple servers for fault tolerance). **Recursive vs Iterative queries**: In a **recursive query**, the DNS client (or recursive resolver) requests the DNS server to fully resolve the query and return the final answer, with the server performing all necessary queries to other servers on behalf of the client. In an **iterative query**, the DNS server returns the best answer it has (often a referral to another server) and the client must query the referred server directly, continuing until the final answer is obtained. Recursive queries simplify client implementation but place more load on recursive resolvers, while iterative queries distribute the query load across multiple servers in the DNS hierarchy.

---

## 10.3. Explain DNS caching technique. What is the advantages and disadvantages of it.

**DNS caching** stores DNS query responses (domain name to IP address mappings) in memory for a period specified by the TTL (Time-To-Live) value, allowing subsequent queries for the same domain to be answered immediately from cache without querying authoritative servers. **Advantages**: **Reduced latency** (faster responses from local cache), **Reduced network traffic** (fewer queries to authoritative servers), **Reduced server load** (less processing on DNS servers), **Improved reliability** (cached answers available even if authoritative servers are temporarily unavailable), and **Cost savings** (less bandwidth and server resources). **Disadvantages**: **Stale data** (cached records may become outdated if IP addresses change before TTL expires, causing connectivity issues), **Propagation delay** (changes take time to propagate as old cached records expire), **Cache poisoning** (security risk if malicious data is cached), and **Inconsistent views** (different resolvers may have different cached data, leading to inconsistent responses).

---

## 10.4. Explain NTP (Network Time Protocol) clock filter algorithm.

The **NTP clock filter algorithm** processes multiple time samples from each peer to select the best, most accurate time reference by filtering out outliers and noise. **Process**: NTP collects multiple time offset samples (typically 8) from each peer, applies statistical analysis to identify and reject samples that are statistical outliers (using algorithms like the select algorithm that identifies the "truechimers" - samples consistent with the majority), and selects the sample with the lowest jitter and best precision. The algorithm uses **intersection algorithm** to find samples that agree within statistical bounds, **clustering algorithm** to group similar samples, and **combining algorithm** to average the selected samples, producing a filtered time offset that is more accurate and stable than any single sample, reducing the impact of network jitter, packet loss, and clock errors on time synchronization accuracy.

---

## 10.5. How NTP maintains accuracy and stability, including the roles of multiple peers, clock filters, selection/combining algorithms, and the feedback loop.

**NTP maintains accuracy and stability** through a multi-layered approach: **Multiple peers** provide redundancy and cross-validation (comparing time from different sources to detect errors), **clock filter algorithm** processes multiple samples from each peer to remove outliers and noise, **selection algorithm** identifies the best peers (truechimers) that agree statistically, **combining algorithm** averages selected peer offsets to produce a more accurate time, and **feedback loop** continuously adjusts the local clock using the filtered time offset, gradually synchronizing rather than making abrupt changes. The system uses **stratum levels** (distance from reference clocks) to prefer more accurate sources, **root dispersion** to track accumulated errors, and **clock discipline** to smoothly adjust clock frequency and phase, ensuring long-term stability and accuracy even when individual time sources have errors or network conditions vary.

---

## 10.6. Explain how the DHCP service operates in an ISP network. Describe the main DHCP functions, how IP addresses are assigned to customers, and what role DHCP plays in managing large-scale subscriber networks.

**DHCP operation in ISP networks**: When a customer's device connects, it sends a **DHCP Discover** broadcast, the ISP's **DHCP server** responds with a **DHCP Offer** containing an available IP address, subnet mask, default gateway, DNS servers, and lease time, the client sends a **DHCP Request** to accept the offer, and the server sends a **DHCP Ack** to confirm the assignment. **Main functions**: **IP address allocation** (assigning unique IPs from address pools), **Configuration distribution** (providing gateway, DNS, NTP server addresses), **Lease management** (temporary address assignments with renewal/expiration), and **Address tracking** (maintaining records of assigned addresses). **Large-scale management**: ISPs use **DHCP relay agents** on access routers to forward requests to centralized DHCP servers, **address pools** organized by geographic regions or service tiers, **lease time management** to balance address availability and stability, and **logging/monitoring** to track address usage, detect conflicts, and manage address space efficiently across thousands of subscribers.

---
