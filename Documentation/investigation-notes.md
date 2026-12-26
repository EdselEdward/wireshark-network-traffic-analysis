# Wireshark Network Traffic Analysis – Investigation Notes

## 1. Project Overview

This document records the observations and findings from five practical network traffic analysis exercises performed using Wireshark.

The exercises covered DNS resolution, TCP connection establishment, HTTP communication, HTTPS/TLS encryption, and the investigation of unusual DNS responses.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox 7.2.16 |
| Operating System | Windows 11 |
| Packet Analysis Tool | Wireshark |
| Capture Interface | Ethernet 2 |
| VM IP Address | 10.0.3.15 |
| DNS Resolver | 1.1.1.1 |
| Network Mode | VirtualBox NAT |

The Windows 11 virtual machine used its NAT adapter for the exercises. Its separate internal network adapter was left unchanged to preserve the existing Active Directory lab environment.

---

## 3. Exercise 1 – DNS Analysis

**Objective:** Observe DNS queries and responses and identify the resolved IP addresses returned by a DNS server.

### Command Used

```cmd
nslookup example.com 1.1.1.1
```

### Wireshark Display Filter

```wireshark
dns
```

### Observations

- A DNS query was sent from `10.0.3.15` to `1.1.1.1`.
- A corresponding DNS response was received.
- The DNS response contained both A and AAAA records.
- A records provided IPv4 addresses, while AAAA records provided IPv6 addresses.
- The successful `nslookup` output confirmed that the hostname had been resolved.

### Screenshots

- `01-dns-query-response.png` – DNS query and response packets.
- `02-dns-response-details.png` – DNS response details showing A and AAAA records.
- `03-dns-resolution.png` – Successful DNS resolution using nslookup.

### Capture File

`dns-analysis.pcapng`

### Finding

DNS traffic was successfully captured and analyzed. The response demonstrated how DNS translates a hostname into corresponding IP addresses.

---

## 4. Exercise 2 – TCP Three-Way Handshake and Follow TCP Stream

**Objective:** Examine TCP connection establishment and inspect the data exchanged within a TCP stream.

### Command Used

```cmd
curl.exe -I https://example.com
```

### Initial SYN Packet Observations

- Source IP: `10.0.3.15`
- Source Port: `61940`
- Destination Port: `80`
- Relative Sequence Number: `0`
- TCP Flags: `0x002`
- SYN Flag: Set

### Three-Way Handshake

The TCP connection establishment process was examined through its three packets:

1. **SYN:** The client initiated the connection.
2. **SYN-ACK:** The destination acknowledged the request and responded with its own SYN.
3. **ACK:** The client acknowledged the response, completing the handshake.

The SYN-ACK packet showed:

- Source Port: `80`
- Destination Port: `61940`
- TCP Flags: `0x012` (SYN and ACK)

The final ACK was identified using a TCP display filter.

```wireshark
tcp.flags.syn == 0 && tcp.flags.ack == 1 && ip.addr == 10.0.3.15
```

### Follow TCP Stream

The first TCP packet was selected and the **Follow → TCP Stream** feature was used.

Readable HTTP-related content was displayed in the stream, demonstrating how Wireshark can reconstruct and present the data exchanged within a TCP conversation.

### Screenshots

- `04-tcp-three-way-handshake.png` – TCP SYN, SYN-ACK, and ACK packets.
- `05-follow-tcp-stream.png` – Reconstructed TCP stream.

### Capture File

`tcp-handshake.pcapng`

### Finding

The TCP handshake demonstrated the connection-establishment process, while Follow TCP Stream provided a consolidated view of the communication.

---

## 5. Exercise 3 – HTTP Traffic Analysis

**Objective:** Inspect HTTP requests and responses and identify information transmitted through unencrypted HTTP communication.

### Command Used

```cmd
curl.exe -I http://neverssl.com
```

### Wireshark Display Filter

```wireshark
http
```

### HTTP Request Observations

The HTTP request was identified as a HEAD request.

Key details:

- Request Method: `HEAD`
- Request URI: `/`
- Host: `neverssl.com`
- HTTP Version: `HTTP/1.1`

### HTTP Response Observations

The corresponding server response contained:

- Status Code: `200`
- Response Phrase: `OK`

The request and response headers were readable in Wireshark because the communication used unencrypted HTTP.

### Screenshots

- `06-http-request.png` – HTTP HEAD request and expanded packet details.
- `07-http-response.png` – HTTP response showing status code 200 OK.

### Capture File

`http-analysis.pcapng`

### Finding

The exercise demonstrated that HTTP communication can expose request and response information in readable form because the traffic is not encrypted.

---

## 6. Exercise 4 – HTTPS and TLS Analysis

**Objective:** Examine the TLS handshake and identify which information remains visible when encrypted communication is established.

### Command Used

```cmd
curl.exe -I https://example.com
```

### Wireshark Display Filter

```wireshark
tls
```

### TLS Client Hello

The Client Hello packet was inspected.

Key observations:

- TLS Client Hello message identified.
- Server Name Indication (SNI): `example.com`.
- Supported cipher suites were visible.
- TLS version information was available.

### TLS Server Hello

The Server Hello packet was inspected.

The selected TLS version was:

`TLS 1.2`

### Encrypted Application Data

TLS Application Data packets were identified and inspected.

Unlike the HTTP exercise, the application data was not displayed as ordinary readable plaintext.

### Screenshots

- `08-tls-client-hello.png` – TLS Client Hello details.
- `09-tls-server-hello.png` – TLS Server Hello showing the selected version.
- `10-tls-encrypted-application-data.png` – TLS Application Data packet.

### Capture File

`tls-analysis.pcapng`

### Finding

The exercise demonstrated that although certain connection details, such as SNI and handshake information, may remain visible, TLS protects application data through encryption.

---

## 7. Exercise 5 – Suspicious DNS Traffic Investigation

**Objective:** Investigate unusual DNS query responses and determine whether the observed results indicate successful resolution, nonexistent domains, or another DNS condition.

### Commands Used

```cmd
nslookup test1.example.com 1.1.1.1
nslookup test2.example.com 1.1.1.1
nslookup test3.example.com 1.1.1.1
```

### Wireshark Display Filter

```wireshark
dns
```

### Observations

Three DNS queries were generated and examined.

All three responses showed:

- Reply Code: `No error` (NOERROR)
- Answer RRs: `0`

### Interpretation

The DNS server returned successful DNS responses, but no answer records were provided.

This behavior is consistent with a **NODATA response**.

It is important to distinguish this from NXDOMAIN:

- **NOERROR with zero answers:** The DNS query received a successful response, but no requested record was returned.
- **NXDOMAIN:** The queried domain name does not exist.

The observed responses were not evidence of malicious activity. The exercise used reserved example domains as a controlled simulation to practice identifying and interpreting unusual DNS responses.

### Screenshots

- `11-suspicious-dns-queries.png` – The three DNS queries.
- `12-suspicious-dns-response.png` – DNS response details showing NOERROR and zero answer records.

### Capture File

`suspicious-dns-analysis.pcapng`

### Finding

The investigation demonstrated how to inspect unusual DNS responses, interpret response codes, and distinguish NODATA from NXDOMAIN without incorrectly classifying benign traffic as malicious.

---

## 8. Evidence and Capture Inventory

### Packet Capture Files

| Capture File | Exercise |
|---|---|
| `dns-analysis.pcapng` | DNS analysis |
| `tcp-handshake.pcapng` | TCP handshake and stream |
| `http-analysis.pcapng` | HTTP request and response |
| `tls-analysis.pcapng` | HTTPS/TLS analysis |
| `suspicious-dns-analysis.pcapng` | Suspicious DNS investigation |

### Screenshots

| Screenshot Range | Evidence |
|---|---|
| 01–03 | DNS analysis |
| 04–05 | TCP handshake and Follow TCP Stream |
| 06–07 | HTTP analysis |
| 08–10 | TLS analysis |
| 11–12 | Suspicious DNS investigation |

---

## 9. Skills Demonstrated

- Network packet capture and traffic inspection.
- DNS query and response analysis.
- IPv4 and IPv6 DNS record identification.
- TCP three-way handshake analysis.
- TCP stream reconstruction.
- HTTP request and response inspection.
- TLS handshake analysis.
- Identification of SNI and cipher suite information.
- Recognition of encrypted application data.
- DNS response-code interpretation.
- Distinguishing NODATA from NXDOMAIN.
- Documenting technical findings and maintaining packet-capture evidence.

## 10. Conclusion

This project provided practical experience using Wireshark to capture and analyze different types of network traffic.

The exercises demonstrated how DNS resolution works, how TCP connections are established, how HTTP requests and responses can expose readable information, and how TLS protects application data through encryption.

The DNS investigation also provided experience interpreting unusual DNS responses without automatically treating them as malicious.

Together, these exercises strengthened practical skills in network traffic analysis, protocol inspection, troubleshooting, and basic security investigation.
