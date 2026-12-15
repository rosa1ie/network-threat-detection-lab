# Day 3 — Linux Network Baseline & Troubleshooting

## 1. Objective
Investigate Linux network configuration, listening sockets, DNS resolution, and TCP connection behavior using host-level and packet-level evidence.

## 2. Lab Environment
- Host OS: macOS
- Hypervisor: UTM
- Guest OS: Ubuntu Server ARM64
- VM hostname: securitylab1
- VM IPv4 address: 192.168.64.2/24
- Capture interface: lo (Linux loopback)
- Network interface: enp0s1 (VM virtual NIC)
- Network mode: Shared

## 3. Interface & Routing
### Commands
- ip -br address (network I/F, VM IP, subnet prefix)
- ip route (default G/W)
- ip route get 1.1.1.1 (linux kernel's routing decision when connect to internet)

### Observations
Network Interface Configuration (ip -br address)
- Interface: enp0s1
- Interface state: UP
- IPv4 address: 192.168.64.2/24
- Default gateway: 192.168.64.1

Routing Decision — External Destination (ip route get 1.1.1.1)
- Destination IP: 1.1.1.1
- Selected outgoing interface: enp0s1
- Selected source IP: 192.168.64.2
- Next-hop gateway: 192.168.64.1

Routing Decision — Loopback Destination (ip route get 127.0.0.1)
- Destination IP: 127.0.0.1
- Selected outgoing interface: lo
- Selected source IP: 127.0.0.1
- Next-hop gateway: Not required

## 4. Socket Investigation
### TCP Port 8000 (ss -lntp | grep ':8000')
- Listening process: python3 (HTTP server)
- Listening IP and port: 127.0.0.1:8000
- TCP connection result: Successful
- HTTP response: 200 OK

### TCP Port 8001
- Listening process: None observed
- TCP connection result: connection refused
- Observed TCP flags: SYN followed by RST/ACK

## 5. Packet Capture Evidence

| Property | Value |
|---|---|
| Capture interface | `enp0s1` (requires verification) |
| Capture filename | `loopback_120926.pcap` |
| Local capture directory | `~/security-lab1/pcaps/` |
| Source IP | `127.0.0.1` |
| Destination IP | `127.0.0.1` |

### Successful Connection Packet Evidence

| Timestamp | Src Port | Dst Port | Flags | Seq | Ack |
|---|---:|---:|---|---:|---:|
| 03:34:50.228011 | 50056 | 8000 | SYN | 1711808466 | — |
| 03:34:50.228058 | 8000 | 50056 | SYN/ACK | 3301758262 | 1711808467 |
| 03:34:50.228077 | 50056 | 8000 | ACK | — | 1 |

**Result:** TCP three-way handshake completed successfully.

### Failed Connection Packet Evidence

| Timestamp | Src Port | Dst Port | Flags | Seq | Ack |
|---|---:|---:|---|---:|---:|
| 03:34:51.636621 | 46966 | 8001 | SYN | 3209790514 | — |
| 03:34:51.636637 | 8001 | 46966 | RST/ACK | 0 | 3209790515 |

**Result:** TCP connection refused.

### Port Analysis

| Property | Observed Value |
|---|---|
| Client ephemeral ports | 50056, 46966 |
| Successful destination port | 8000 |
| Refused destination port | 8001 |
| RST source port | 8001 |

## 6. DNS & HTTPS Investigation
- DNS resolver: Current DNS Server: 192.168.64.1
- dig example.com result: status: NOERROR (curl --noproxy '*' -Iv --max-time 10 https://example.com)
- .invalid domain query result: status: NXDOMAIN (dig no-such-lab-host.invalid)
- HTTP status code, if received: 200 OK

## 7. Assessment
### Confirmed observations
The Ubuntu host had a listening TCP socket on port 8000 associated with the Python3 HTTP server. No listener was observed on TCP port 8001 during the investigation.
A successful TCP handshake and HTTP response were observed for port 8000, while the connection attempt to port 8001 received a RST/ACK.

The host-level socket information supports the hypothesis that the connection to port 8001 was refused because no application was listening on that port.

## 8. Limitations
This controlled experiment does not establish how the system would behave under other firewall policies, remote network conditions, or production traffic loads.
- Loopback traffic does not traverse the VM's external network interface or physical network.
- A successful loopback connection does not prove external network connectivity or remote service accessibility.
- A TCP RST/ACK alone cannot conclusively distinguish a closed port from an active firewall rejection.
- A successful DNS query and HTTPS request to one destination do not guarantee connectivity to all external services.
- The packet capture represents a limited observation period and does not establish long-term network stability.
- The loopback packet capture does not provide packet-level evidence of external DNS or HTTPS traffic.

## 9. Security Engineering Relevance
This investigation demonstrates how host-level and packet-level evidence can be correlated to identify network connectivity issues and distinguish between service failures and potential security policy enforcement.

These techniques are applicable to:
- Investigating firewall-related connectivity failures.
- Identifying unexpected listening services and potential attack surfaces.
- Distinguishing DNS, TCP, TLS, and application-layer failures.
- Establishing normal network behavior for anomaly detection.
- Supporting incident response through evidence-based root cause analysis.

Correlating multiple evidence sources reduces the risk of misdiagnosing operational failures as security incidents.

## 10. Next Steps
- Capture external DNS and HTTPS traffic on enp0s1.
- Compare loopback traffic with external network traffic.
- Investigate the difference between TCP connection refusal and connection timeout.
- Inspect Linux firewall rules and correlate them with packet behavior.
- Test the accessibility of the HTTP server from the macOS host.
- Document how different IP binding configurations affect service exposure.