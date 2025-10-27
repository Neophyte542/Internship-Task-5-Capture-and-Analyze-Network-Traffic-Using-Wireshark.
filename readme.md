🦈 Wireshark Network Traffic Analysis
📘 Project Overview

This project focuses on capturing and analyzing real-time network packets using Wireshark, a free and open-source protocol analyzer.
The objective is to study how data travels over a network, identify different communication protocols, and understand how Wireshark can be used for traffic inspection, troubleshooting, and cybersecurity analysis.

🎯 Objective

To capture live network traffic, filter and identify common protocols (like DNS, HTTP, and ICMP), and analyze the structure of packets to gain practical insight into network communication.

🧰 Tools Used
Tool	Purpose
Wireshark	Packet capture and analysis
Kali Linux / Windows / macOS	Operating system used for capture
Browser & Ping utility	To generate real-time network traffic
⚙️ Setup and Procedure
1️⃣ Install Wireshark

On Kali Linux:

sudo apt update
sudo apt install wireshark -y


During installation, select Yes when asked if non-superusers should be able to capture packets.

On Windows:
Download from Wireshark.org

Install Npcap (required for packet capturing).

2️⃣ Start Packet Capture

Launch Wireshark

Select your active network interface (usually eth0 or wlan0)

Click the blue shark fin icon to start capturing

Keep it running for about 1 minute

3️⃣ Generate Network Traffic

While Wireshark is capturing:

Open a browser and visit websites such as http://example.com or https://google.com

Run:

ping 8.8.8.8 -c 4
nslookup openai.com


This generates DNS, ICMP, and HTTP packets for analysis.

4️⃣ Stop and Save the Capture

Click the red square (Stop) button after a minute.
Save the capture file:

File → Save As → network_traffic_analysis.pcap

🔍 Packet Filtering and Analysis

Use Wireshark display filters to focus on specific protocols:

Protocol	Filter	Description
DNS	dns	Domain name lookups
HTTP	http	Web requests and responses
TCP	tcp	Connection establishment & management
ICMP	icmp	Ping packets and error messages
ARP	arp	Local device communication
TLS	tls	Encrypted HTTPS traffic
Example Analysis:

DNS:
Shows name resolution queries (A, AAAA, PTR records).
Example: Standard query A www.google.com

HTTP:
Displays GET/POST requests and response headers.
Example: GET /index.html HTTP/1.1

ICMP:
Ping echo requests and replies.
Example: Echo (ping) request, id=0x1, seq=1

📊 Identified Protocols Summary
Protocol	Function	Observation
DNS	Resolves domain names to IPs	Queries to 8.8.8.8 observed
HTTP	Web browsing traffic	GET and 200 OK responses seen
ICMP	Connectivity check	Echo requests/replies successful
TCP	Reliable data transfer	3-way handshake captured
ARP	Local address resolution	Who-has 192.168.1.1 requests
📁 Deliverables
File	Description
network_traffic_analysis.pcap	Wireshark packet capture file
wireshark_report.md	Report summarizing protocols and findings
README.md	Project documentation and guide
🧠 Key Learnings

How to capture and inspect network packets using Wireshark

Identification and filtering of common network protocols

Understanding packet structure and header details

Practical insight into how the OSI layers interact


### Observations
- DNS packets show domain lookups for visited websites.
- HTTP packets show successful GET requests and 200 OK responses.
- ICMP packets confirm connectivity via ping.
- TCP packets include SYN, ACK, and FIN flags for connection management.

### Conclusion
Wireshark successfully captured and displayed multiple network protocols, helping visualize communication between hosts.  
The analysis provides foundational experience in traffic inspection and packet-level network forensics.


Real-world skill for network monitoring and security analysis
