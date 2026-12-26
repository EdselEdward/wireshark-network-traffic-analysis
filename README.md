# Wireshark Network Traffic Analysis

## Project Overview

This project explores network traffic analysis using Wireshark in a virtualized Windows environment. The objective was to capture, inspect, and analyze network packets to understand how common network protocols operate and investigate potentially suspicious network activity.

Five practical exercises were conducted, covering DNS, TCP, HTTP, HTTPS/TLS, and suspicious DNS traffic patterns.

## Project Objectives

- Capture and analyze live network traffic.
- Understand DNS queries, responses, and resource records.
- Examine the TCP three-way handshake.
- Inspect HTTP requests and server responses.
- Analyze TLS handshakes and encrypted application data.
- Investigate unusual DNS resolution patterns.
- Develop practical packet analysis and network troubleshooting skills.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Network packet capture and analysis |
| Oracle VirtualBox 7.2.16 | Virtualized lab environment |
| Windows 11 | Operating system used for traffic generation and analysis |
| Command Prompt | Generate DNS lookups and HTTP/HTTPS requests |
| Cloudflare DNS (1.1.1.1) | DNS resolution testing |

## Lab Environment

The project was conducted in a virtualized environment using Oracle VirtualBox.

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox 7.2.16 |
| Virtual Machine | Windows 11 |
| Capture Interface | Ethernet 2 |
| VM IP Address | `10.0.3.15` |
| Network Mode | VirtualBox NAT |
| Packet Analyzer | Wireshark |

### Lab Architecture

The Windows 11 virtual machine generated network traffic through its VirtualBox NAT network adapter. Wireshark captured and analyzed the resulting packets.

**Traffic flow:**

`Windows 11 VM (10.0.3.15) → VirtualBox NAT → External Network Services`

External services used during testing included Cloudflare DNS (`1.1.1.1`), `example.com`, and `neverssl.com`.

---

## Practical Exercises & Findings

### 1. DNS Traffic Analysis

**Objective:** Examine DNS queries and responses and identify the different DNS record types returned by a resolver.

**Activities:**
- Generated DNS lookups using `nslookup`.
- Used Cloudflare DNS (`1.1.1.1`) as the resolver.
- Captured and examined DNS query and response packets.
- Inspected A and AAAA records in DNS responses.

**Findings:**
- Successfully resolved `example.com`.
- Identified IPv4 A records and IPv6 AAAA records.
- Observed DNS communication between the Windows VM (`10.0.3.15`) and the resolver (`1.1.1.1`).
- An initial timeout occurred before a successful DNS response was received.

**Wireshark display filter:**

`dns`

**Evidence:** Three screenshots documenting the query, response details, and successful DNS resolution.

### 2. TCP Three-Way Handshake Analysis

**Objective:** Understand how TCP establishes a connection between a client and a server.

**Activities:**
- Generated network traffic using `curl.exe`.
- Captured TCP handshake packets.
- Examined TCP flags, source and destination ports, and sequence numbers.
- Used Wireshark's Follow TCP Stream feature to reconstruct a TCP conversation.

**Findings:**

Successfully identified the three stages of the TCP three-way handshake:

| Stage | TCP Flags | Description |
|---|---|---|
| SYN | `0x002` | Client initiates a connection |
| SYN-ACK | `0x012` | Server acknowledges the request |
| ACK | ACK flag set | Client acknowledges the server's response |

**Observed packet details:**
- Client IP: `10.0.3.15`
- Client source port: `61940`
- Destination port: `80`
- Initial relative sequence number: `0`

The Follow TCP Stream feature was also used to examine the reconstructed conversation and view readable HTTP/1.1 content.

**Evidence:** Two screenshots documenting the handshake and TCP stream.

### 3. HTTP Traffic Analysis

**Objective:** Inspect unencrypted HTTP communication and understand HTTP request and response headers.

**Test command:**

`curl.exe -I http://neverssl.com`

**Activities:**
- Generated an HTTP HEAD request.
- Captured the request and server response.
- Examined the HTTP method, request URI, Host header, and response status.

**Findings:**

| HTTP Field | Observed Value |
|---|---|
| Request Method | `HEAD` |
| Request URI | `/` |
| Host | `neverssl.com` |
| Response Status | `200` |
| Response Phrase | `OK` |

The request and response headers were visible in readable form because the communication used unencrypted HTTP.

**Wireshark display filter:**

`http`

**Evidence:** Two screenshots documenting the HTTP request and response.

### 4. HTTPS and TLS Traffic Analysis

**Objective:** Examine TLS negotiation and identify how encrypted application traffic appears in Wireshark.

**Test command:**

`curl.exe -I https://example.com`

**Activities:**
- Captured HTTPS communication.
- Examined the TLS Client Hello and Server Hello messages.
- Inspected Server Name Indication (SNI) and supported cipher suites.
- Examined TLS Application Data packets.

**Findings:**

| TLS Component | Observation |
|---|---|
| Client Hello | Identified |
| Server Name (SNI) | `example.com` |
| Server Hello | Identified |
| Negotiated TLS Version | TLS 1.2 |
| Cipher Suites | Inspected |
| Application Data | Identified as encrypted traffic |

The Client Hello revealed the requested server name through SNI. The Server Hello showed that TLS 1.2 was selected. Application Data packets demonstrated that the transmitted application content was not readable as ordinary plaintext in the packet inspection.

**Wireshark display filter:**

`tls`

**Evidence:** Three screenshots documenting the Client Hello, Server Hello, and encrypted Application Data.

### 5. Suspicious DNS Traffic Investigation

**Objective:** Investigate repeated DNS requests and examine unusual DNS resolution results.

**Test domains:**
- `test1.example.com`
- `test2.example.com`
- `test3.example.com`

**DNS resolver:** `1.1.1.1`

**Activities:**
- Generated multiple DNS queries using `nslookup`.
- Captured the resulting DNS requests and responses.
- Examined DNS response codes and Answer Resource Records.
- Compared the results across all three domains.

**Findings:**

| Domain | DNS Reply Code | Answer RRs |
|---|---|---:|
| test1.example.com | NOERROR | 0 |
| test2.example.com | NOERROR | 0 |
| test3.example.com | NOERROR | 0 |

All three responses returned `NOERROR` with zero answer records.

These results are consistent with DNS NODATA responses: the resolver successfully responded to the queries but did not return any answer records.

**Security observation:**

Repeated DNS queries with empty answers can warrant further investigation in an appropriate security context. However, these controlled test results do not establish malicious activity. The exercise demonstrated how to identify and interpret unusual DNS resolution patterns.

**Wireshark display filter:**

`dns`

**Evidence:** Two screenshots documenting the DNS queries and response details.

---

## Screenshots & Evidence

The repository includes 12 screenshots documenting the practical exercises.

| Screenshot | Description |
|---|---|
| 01 | DNS query and response |
| 02 | DNS response details |
| 03 | Successful DNS resolution |
| 04 | TCP three-way handshake |
| 05 | Follow TCP Stream |
| 06 | HTTP request |
| 07 | HTTP response |
| 08 | TLS Client Hello |
| 09 | TLS Server Hello |
| 10 | TLS encrypted Application Data |
| 11 | Suspicious DNS queries |
| 12 | Suspicious DNS response |

Screenshots are stored in the `screenshots/` directory.

## Packet Capture Files

Five packet captures are included to support independent examination of the network traffic.

| File | Description |
|---|---|
| `dns-analysis.pcapng` | DNS queries and responses |
| `tcp-handshake.pcapng` | TCP connection establishment |
| `http-analysis.pcapng` | HTTP request and response traffic |
| `tls-analysis.pcapng` | TLS negotiation and encrypted application data |
| `suspicious-dns-analysis.pcapng` | Repeated DNS queries and responses |

Packet captures are stored in the `captures/` directory.

## Repository Structure

```text
wireshark-network-traffic-analysis/
│
├── README.md
│
├── captures/
│   ├── dns-analysis.pcapng
│   ├── tcp-handshake.pcapng
│   ├── http-analysis.pcapng
│   ├── tls-analysis.pcapng
│   └── suspicious-dns-analysis.pcapng
│
├── screenshots/
│   ├── 01-dns-query-response.png
│   ├── 02-dns-response-details.png
│   ├── 03-dns-resolution.png
│   ├── 04-tcp-three-way-handshake.png
│   ├── 05-follow-tcp-stream.png
│   ├── 06-http-request.png
│   ├── 07-http-response.png
│   ├── 08-tls-client-hello.png
│   ├── 09-tls-server-hello.png
│   ├── 10-tls-encrypted-application-data.png
│   ├── 11-suspicious-dns-queries.png
│   └── 12-suspicious-dns-response.png
│
└── documentation/
    └── investigation-notes.md
```

## Key Skills Demonstrated

- Network traffic capture and packet inspection.
- DNS query and response analysis.
- TCP connection establishment and handshake analysis.
- HTTP request and response inspection.
- TLS handshake and encryption analysis.
- Identification and interpretation of DNS response patterns.
- Use of Wireshark display filters.
- Network troubleshooting and technical documentation.
- Virtualized cybersecurity lab configuration.

## Conclusion

This project provided practical experience with network traffic analysis using Wireshark.

Through five hands-on exercises, I developed a better understanding of how devices communicate over networks, how common protocols operate, how encrypted traffic can be examined, and how unusual network activity can be investigated.

The project also strengthened my ability to capture network traffic, interpret packet-level information, identify protocol behaviour, and document technical findings.

---

**Project Type:** Cybersecurity / Network Traffic Analysis

**Tools:** Wireshark, Oracle VirtualBox, Windows 11

**Status:** Completed
