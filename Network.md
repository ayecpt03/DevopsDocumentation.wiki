1. OSI Model <br/>
The OSI (Open Systems Interconnection) model is a conceptual framework used to understand and describe how different networking protocols interact. It divides network communication into seven distinct layers: <br/>
 <br/>
Physical Layer: Deals with the hardware and transmission media (e.g., cables, switches). <br/>
Data Link Layer: Manages node-to-node data transfer and handles error detection and correction (e.g., Ethernet). <br/>
Network Layer: Handles routing and forwarding of data packets between devices across networks (e.g., IP addresses). <br/>
Transport Layer: Ensures reliable data transfer and flow control between hosts (e.g., TCP, UDP). <br/>
Session Layer: Manages sessions or connections between applications (e.g., establishing, maintaining, and terminating sessions). <br/>
Presentation Layer: Translates data formats and encryption/decryption (e.g., data compression, conversion between formats). <br/>
Application Layer: Provides network services directly to applications (e.g., HTTP, FTP, SMTP). <br/>
2. IPv4 <br/>
IPv4 (Internet Protocol version 4) is one of the core protocols of the Internet Protocol Suite. It is used to identify devices on a network through an IP address. Key features include: <br/>
 <br/>
Address Format: IPv4 addresses are 32-bit numbers typically expressed in decimal format as four octets separated by dots (e.g., 192.168.1.1). <br/>
Address Space: Provides approximately 4.3 billion unique addresses. <br/>
Subnetting: Divides IP address space into smaller subnetworks to improve network management and efficiency. <br/>
3. Subnetting <br/>
Subnetting is the process of dividing a larger IP network into smaller, manageable sub-networks (subnets). This helps optimize network performance and security. <br/>
 <br/>
Subnet Mask: A 32-bit mask that determines the network and host portions of an IP address. For example, a subnet mask of 255.255.255.0 means the first 24 bits are the network part and the remaining 8 bits are used for host addresses. <br/>
CIDR Notation: Classless Inter-Domain Routing notation is used to specify IP addresses and their associated network prefix (e.g., 192.168.1.0/24). <br/>
4. Static vs. Stateful Firewalling <br/>
Static Firewalling: <br/>
 <br/>
Definition: Also known as a stateless firewall, it filters traffic based on predefined rules without considering the state of the connection. <br/>
Operation: Rules are set up to allow or block traffic based on criteria like IP address, port number, and protocol. Each packet is evaluated independently. <br/>
Pros: Simple and faster processing. <br/>
Cons: Less secure, as it does not track connection states or contexts. <br/>
Stateful Firewalling: <br/>
 <br/>
Definition: Tracks the state of active connections and makes filtering decisions based on the state and context of the traffic. <br/>
Operation: Maintains a state table to monitor the status of active connections. Allows or blocks traffic based on the state of the connection (e.g., established, related, or new). <br/>
Pros: More secure, as it can enforce rules based on connection state and context. <br/>
Cons: More complex and potentially slower than static firewalls. <br/>
5. DNS (Domain Name System) <br/>
DNS (Domain Name System) is a system that translates human-readable domain names into IP addresses used by computers to locate each other on a network. <br/>
 <br/>
Domain Name Resolution: When you enter a URL (e.g., www.example.com) into a browser, DNS resolves this domain name into an IP address (e.g., 192.0.2.1). <br/>
DNS Hierarchy: Consists of a hierarchical structure with various levels, including root servers, top-level domains (TLDs), and authoritative DNS servers for individual domains. <br/>
DNS Records: Different types of records provide various information, such as: <br/>
A Record: Maps a domain name to an IPv4 address. <br/>
AAAA Record: Maps a domain name to an IPv6 address. <br/>
MX Record: Specifies mail servers for the domain. <br/>
CNAME Record: Maps a domain name to another domain name. <br/>
Understanding these concepts provides a solid foundation for networking and helps in designing, managing, and troubleshooting networks effectively. <br/>
 <br/>
 <br/>
 <br/>
 <br/>