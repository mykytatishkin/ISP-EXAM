## 1.1 Explain the main components of Internet architecture. Describe the purpose and responsibilities of each component? 

The Internet architecture consists of **end systems** (clients and servers that run applications and generate data), **access networks** (connect devices to the Internet), **the Internet core** (routers that forward packets between networks using IP addressing and routing protocols), and **protocols** (layered protocol stack like TCP/IP that ensures reliable data transmission and interoperability). Each component has specific responsibilities: end systems generate and consume data, access networks provide connectivity, routers perform packet forwarding and routing decisions, and protocols define communication rules for global network interoperability.

## 1.2 Explain the expression of network efficiency in the Internet.

Network efficiency in the Internet describes how effectively network resources are used to deliver data, commonly expressed in terms of **throughput** (data successfully transmitted), **latency** (time to reach destination), **packet loss** (frequency of lost data), and **bandwidth utilization**. High efficiency means achieving maximum throughput with minimal delay and packet loss, while avoiding congestion and unnecessary retransmissions.

## 1.3 Describe the ISP classification model. What types of ISPs exist, and provide relevant examples.

The ISP classification model organizes Internet Service Providers into a hierarchical structure: **Tier 1 ISPs** (Lumen, AT&T, NTT) operate global backbone networks and reach the entire Internet through settlement-free peering, **Tier 2 ISPs** (Telia Carrier, Cogent, GTT) have regional/national coverage using a mix of peering and paid transit, and **Tier 3 ISPs** (local fiber, cable, mobile providers) are local access providers that purchase transit from higher-tier ISPs. This model ensures global connectivity while distributing costs and responsibilities across different network levels.

## 1.4. Explain ISP Interconnection Tier Structure. What is an Internet Exchange Point (IXP)?

ISPs are interconnected in a hierarchical tier structure: **Tier 1 ISPs** (Lumen, NTT, AT&T) have global reach and access the entire Internet through settlement-free peering without paying for transit, **Tier 2 ISPs** operate at national/regional levels using a mix of peering and paid transit, and **Tier 3 ISPs** are local providers that purchase transit from higher-tier ISPs. An **Internet Exchange Point (IXP)** is a physical infrastructure where multiple ISPs interconnect directly to exchange traffic locally, reducing latency and transit costs while improving network performance.

## 1.5. List the classification of services based on the OSI model used on the Internet. What are cloud service providers? 

Services on the Internet are classified by OSI layers: **Application Layer** (HTTP/HTTPS, email, FTP, DNS), **Presentation Layer** (data translation, encryption SSL/TLS, compression), **Session Layer** (RPC, NetBIOS), **Transport Layer** (TCP, UDP), **Network Layer** (IP routing and addressing), **Data Link Layer** (Ethernet, Wi-Fi switching), and **Physical Layer** (fiber optics, copper, wireless transmission). **Cloud service providers** (AWS, Azure, Google Cloud) deliver computing resources, storage, networking, software, and platforms over the Internet on demand through IaaS, PaaS, and SaaS models, enabling organizations to access scalable IT resources without physical hardware investment.

## 1.6. How do satellite-based Internet systems, such as Starlink, contribute to global Internet coverage and connectivity (main principles)?

Satellite-based Internet systems like Starlink expand global coverage by providing broadband access to underserved regions (rural, remote, oceanic, disaster-affected areas) using **Low Earth Orbit (LEO) satellites** that orbit closer to Earth than geostationary satellites, reducing latency and improving speeds. **Main principles** include: large satellite constellations providing global overlapping coverage, compact user terminals that communicate directly with satellites, ground stations (gateways) that relay data to the Internet backbone, and dynamic connection management for optimal performance. These systems help close the digital divide and enable connectivity where terrestrial infrastructure is impractical or cost-prohibitive.
