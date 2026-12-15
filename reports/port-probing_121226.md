# Investigation 002 — Controlled Port Probing Analysis

## 1. Objective
Compare an isolated TCP connection refusal with sequential multi-port probing and evaluate whether the observed network behavior is consistent with network service discovery.

## 2. Environment
- Guest OS: Ubuntu Server ARM64
- Hypervisor: UTM
- Capture interface: lo
- Source/Destination IP: 127.0.0.1
- Target ports: TCP 8000–8014
- Capture file: day4-port-probing.pcap
- Traffic generator: curl

## 3. Test Scenarios
### Experiment A — Isolated Connection Failure
- Target port: 8001
- Number of attempts: 2
- Observed TCP flags: [SYN] [RST, ACK]
- Connection result: Connection refused.

### Experiment B — Sequential Port Probing
- Target port range: 8000–8014
- Number of attempts: 16
- Number of unique destination ports: 15
- Sweep duration: 65.977 ms
- Open/listening ports observed: 8000
- Ports returning RST/ACK: 8001-8014

## 4. Packet Evidence

- Source IP: `127.0.0.1`
- Destination IP: `127.0.0.1`

### Initial SYN Evidence

| # | Timestamp | Src Port | Dst Port | Flags | Seq |
|---:|---|---:|---:|---|---:|
| 1 | 03:00:54.812829 | 56566 | 8001 | SYN | 597501166 |
| 2 | 03:00:59.837568 | 49076 | 8000 | SYN | 4290452981 |
| 3 | 03:00:59.853945 | 56572 | 8001 | SYN | 2778419187 |
| 4 | 03:00:59.860662 | 46022 | 8002 | SYN | 2586855167 |
| 5 | 03:00:59.865718 | 46426 | 8003 | SYN | 1189902446 |
| 6 | 03:00:59.870270 | 54330 | 8004 | SYN | 908470397 |
| 7 | 03:00:59.874445 | 36884 | 8005 | SYN | 3118826985 |
| 8 | 03:00:59.878227 | 55682 | 8006 | SYN | 1340710663 |
| 9 | 03:00:59.881804 | 41640 | 8007 | SYN | 3299691626 |
| 10 | 03:00:59.887089 | 39506 | 8008 | SYN | 3932955033 |
| 11 | 03:00:59.890285 | 50446 | 8009 | SYN | 3426385804 |
| 12 | 03:00:59.893132 | 33996 | 8010 | SYN | 4268494174 |
| 13 | 03:00:59.895937 | 34898 | 8011 | SYN | 2038383820 |
| 14 | 03:00:59.898589 | 50894 | 8012 | SYN | 2502283523 |
| 15 | 03:00:59.901071 | 60720 | 8013 | SYN | 4031536558 |
| 16 | 03:00:59.903545 | 34614 | 8014 | SYN | 400352074 |

### Successful TCP Connection Evidence

| Timestamp | Src Port | Dst Port | Flags | Seq | Ack |
|---|---:|---:|---|---:|---:|
| 03:00:59.837568 | 49076 | 8000 | SYN | 4290452981 | — |
| 03:00:59.837613 | 8000 | 49076 | SYN/ACK | 3438570529 | 4290452982 |
| 03:00:59.837638 | 49076 | 8000 | ACK | — | 1 |

**Result:** TCP three-way handshake completed successfully on port 8000.

### Connection Refusal Evidence

Each row represents a SYN request followed by its corresponding RST/ACK response.

| Client Port | Target Port | SYN Timestamp | RST/ACK Timestamp | SYN Seq | RST Ack |
|---:|---:|---|---|---:|---:|
| 56572 | 8001 | 03:00:59.853945 | 03:00:59.853962 | 2778419187 | 2778419188 |
| 46022 | 8002 | 03:00:59.860662 | 03:00:59.860673 | 2586855167 | 2586855168 |
| 46426 | 8003 | 03:00:59.865718 | 03:00:59.865720 | 1189902446 | 1189902447 |
| 54330 | 8004 | 03:00:59.870270 | 03:00:59.870273 | 908470397 | 908470398 |
| 36884 | 8005 | 03:00:59.874445 | 03:00:59.874458 | 3118826985 | 3118826986 |
| 55682 | 8006 | 03:00:59.878227 | 03:00:59.878229 | 1340710663 | 1340710664 |
| 41640 | 8007 | 03:00:59.881804 | 03:00:59.881808 | 3299691626 | 3299691627 |
| 39506 | 8008 | 03:00:59.887089 | 03:00:59.887093 | 3932955033 | 3932955034 |
| 50446 | 8009 | 03:00:59.890285 | 03:00:59.890286 | 3426385804 | 3426385805 |
| 33996 | 8010 | 03:00:59.893132 | 03:00:59.893133 | 4268494174 | 4268494175 |
| 34898 | 8011 | 03:00:59.895937 | 03:00:59.895938 | 2038383820 | 2038383821 |
| 50894 | 8012 | 03:00:59.898589 | 03:00:59.898593 | 2502283523 | 2502283524 |
| 60720 | 8013 | 03:00:59.901071 | 03:00:59.901072 | 4031536558 | 4031536559 |
| 34614 | 8014 | 03:00:59.903545 | 03:00:59.903548 | 400352074 | 400352075 |

All RST/ACK packets have a sequence number of `0`.

**Result:** TCP connection attempts to ports 8001–8014 were refused.

## 5. Behavioral Analysis

### Observed Facts

- The source host initiated TCP connections to 15 distinct destination ports on a single destination IP address within 65.977 ms.
- Destination ports increased sequentially from TCP 8000 to 8014.
- Each connection attempt used a distinct ephemeral source port.
- TCP port 8000 completed a three-way handshake, indicating that the port was accepting TCP connections.
- TCP ports 8001–8014 returned RST/ACK responses, indicating active connection refusals.
- The connection refusal ratio during sequential probing was 93.33% (14 out of 15 attempts).

The observed pattern is consistent with systematic TCP port probing rather than an isolated connection failure.

### Detection Hypothesis

Potential network service discovery activity can be identified by monitoring the number of distinct destination ports on a single source IP address within a defined time window.

A proposed detection condition is:

- Protocol: TCP
- Packet condition: SYN = 1 and ACK = 0
- Grouping: Source IP and destination IP
- Unique destination port threshold: 10 or more
- Observation window: 1 second

A high connection refusal ratio and sequential destination port progression can be used as additional confidence indicators. 
The proposed thresholds are preliminary lab values and require further validation before production deployment. 

### Potential False Positives

Legitimate activities that may generate similar traffic include: 

- Authorized vulnerability assessments and security scans.
- Network monitoring and automated health checks.
- Infrastructure inventory and service discovery tools.
- Application troubleshooting by system administrators.
- Automated integration tests and application deployment validation.
- Misconfigured applications attempting connections across multiple ports.

Additional host telemetry, process information, asset context, and authorized scanning schedules should be reviewed before classifying the activity as malicious.

## 6. Security Assessment

The sequential destination port pattern, short observation window, and high connection refusal ratio are consistent with TCP-based network service discovery.

Unlike an isolated connection failure, the observed activity systematically evaluated multiple destination ports and differentiated between an accepting port and ports returning connection refusals.

However, the packet evidence does not independently establish malicious intent. The traffic was intentionally generated using curl in an authorized, controlled loopback environment.

Assessment:

- Behavioral classification: Sequential TCP port probing.
- Confidence in behavioral classification: High.
- Actual security impact: None identified within the controlled lab.
- Malicious intent: Not established.
- Disposition: Authorized security testing.

## 7. MITRE ATT&CK Mapping

- Framework: MITRE ATT&CK Enterprise
- Tactic: Discovery (TA0007)
- Technique: T1046 — Network Service Discovery
- Mapping type: Behavioral simulation

### Mapping Rationale

The sequential port probing behavior is consistent with the service enumeration activities described under MITRE ATT&CK T1046.

Although the traffic was generated for an authorized local experiment, the observed connection patterns resemble reconnaissance behavior that could be used to identify accessible services in a target environment.

The mapping represents behavioral similarity rather than evidence of an actual adversary operation.

Reference: https://attack.mitre.org/techniques/T1046/

## 8. Limitations

- The capture was collected on the loopback interface, where both source and destination IP addresses were 127.0.0.1.
- The experiment did not evaluate traffic traversing physical interfaces, routers, firewalls, or network security zones.
- The environment did not reproduce production network latency, packet loss, or routing conditions.
- Only a limited range of 15 TCP destination ports was evaluated.
- The experiment did not evaluate UDP probing or silently dropped TCP connections.
- Network packet evidence alone cannot establish malicious intent or independently identify the initiating process.
- TCP handshake completion confirms transport-layer connectivity but does not independently identify the application or service.

## 9. Next Steps

1. Validate the observed connection results against curl execution logs and listening socket information.
2. Develop a Python-based PCAP analyzer that counts distinct destination ports within a configurable sliding time window.
3. Implement retransmission deduplication to avoid inflating connection attempt counts.
4. Correlate initial SYN packets with SYN/ACK and RST/ACK responses to classify connection outcomes.
5. Validate the detection hypothesis using both controlled probing traffic and legitimate application traffic.
6. Evaluate detection accuracy using true positives, false positives, true negatives, and false negatives.
7. Repeat the experiment across two authorized virtual machines to evaluate detection from a network-facing capture interface.
8. Compare the resulting detection logic with Zeek connection logs and Suricata alerts.

Expected outcome:

A reproducible, behavior-based detection mechanism capable of distinguishing isolated TCP connection failures from systematic multi-port probing while minimizing false positives.