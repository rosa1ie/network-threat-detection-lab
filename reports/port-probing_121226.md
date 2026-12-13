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
- Initial SYN evidence: 
03:00:54.812829 IP 127.0.0.1.56566 > 127.0.0.1.8001: Flags [S], seq 597501166, win 65495, options [mss 65495,sackOK,TS val 165967941 ecr 0,nop,wscale 7], length 0
03:00:59.837568 IP 127.0.0.1.49076 > 127.0.0.1.8000: Flags [S], seq 4290452981, win 65495, options [mss 65495,sackOK,TS val 3917894161 ecr 0,nop,wscale 7], length 0
03:00:59.853945 IP 127.0.0.1.56572 > 127.0.0.1.8001: Flags [S], seq 2778419187, win 65495, options [mss 65495,sackOK,TS val 1283782763 ecr 0,nop,wscale 7], length 0
03:00:59.860662 IP 127.0.0.1.46022 > 127.0.0.1.8002: Flags [S], seq 2586855167, win 65495, options [mss 65495,sackOK,TS val 2101564717 ecr 0,nop,wscale 7], length 0
03:00:59.865718 IP 127.0.0.1.46426 > 127.0.0.1.8003: Flags [S], seq 1189902446, win 65495, options [mss 65495,sackOK,TS val 3246991664 ecr 0,nop,wscale 7], length 0
03:00:59.870270 IP 127.0.0.1.54330 > 127.0.0.1.8004: Flags [S], seq 908470397, win 65495, options [mss 65495,sackOK,TS val 3169991722 ecr 0,nop,wscale 7], length 0
03:00:59.874445 IP 127.0.0.1.36884 > 127.0.0.1.8005: Flags [S], seq 3118826985, win 65495, options [mss 65495,sackOK,TS val 3856527552 ecr 0,nop,wscale 7], length 0
03:00:59.878227 IP 127.0.0.1.55682 > 127.0.0.1.8006: Flags [S], seq 1340710663, win 65495, options [mss 65495,sackOK,TS val 1548708593 ecr 0,nop,wscale 7], length 0
03:00:59.881804 IP 127.0.0.1.41640 > 127.0.0.1.8007: Flags [S], seq 3299691626, win 65495, options [mss 65495,sackOK,TS val 2538521367 ecr 0,nop,wscale 7], length 0
03:00:59.887089 IP 127.0.0.1.39506 > 127.0.0.1.8008: Flags [S], seq 3932955033, win 65495, options [mss 65495,sackOK,TS val 3144793099 ecr 0,nop,wscale 7], length 0
03:00:59.890285 IP 127.0.0.1.50446 > 127.0.0.1.8009: Flags [S], seq 3426385804, win 65495, options [mss 65495,sackOK,TS val 1367531636 ecr 0,nop,wscale 7], length 0
03:00:59.893132 IP 127.0.0.1.33996 > 127.0.0.1.8010: Flags [S], seq 4268494174, win 65495, options [mss 65495,sackOK,TS val 73921514 ecr 0,nop,wscale 7], length 0
03:00:59.895937 IP 127.0.0.1.34898 > 127.0.0.1.8011: Flags [S], seq 2038383820, win 65495, options [mss 65495,sackOK,TS val 864190961 ecr 0,nop,wscale 7], length 0
03:00:59.898589 IP 127.0.0.1.50894 > 127.0.0.1.8012: Flags [S], seq 2502283523, win 65495, options [mss 65495,sackOK,TS val 2198168861 ecr 0,nop,wscale 7], length 0
03:00:59.901071 IP 127.0.0.1.60720 > 127.0.0.1.8013: Flags [S], seq 4031536558, win 65495, options [mss 65495,sackOK,TS val 1147546219 ecr 0,nop,wscale 7], length 0
03:00:59.903545 IP 127.0.0.1.34614 > 127.0.0.1.8014: Flags [S], seq 400352074, win 65495, options [mss 65495,sackOK,TS val 1458275951 ecr 0,nop,wscale 7], length 0
- Successful TCP connection evidence: 
03:00:59.837568 IP 127.0.0.1.49076 > 127.0.0.1.8000: Flags [S], seq 4290452981, win 65495, options [mss 65495,sackOK,TS val 3917894161 ecr 0,nop,wscale 7], length 0
03:00:59.837613 IP 127.0.0.1.8000 > 127.0.0.1.49076: Flags [S.], seq 3438570529, ack 4290452982, win 65483, options [mss 65495,sackOK,TS val 3594675522 ecr 3917894161,nop,wscale 7], length 0
03:00:59.837638 IP 127.0.0.1.49076 > 127.0.0.1.8000: Flags [.], ack 1, win 512, options [nop,nop,TS val 3917894161 ecr 3594675522], length 0
- Connection refusal evidence: 
03:00:59.853945 IP 127.0.0.1.56572 > 127.0.0.1.8001: Flags [S], seq 2778419187, win 65495, options [mss 65495,sackOK,TS val 1283782763 ecr 0,nop,wscale 7], length 0
03:00:59.853962 IP 127.0.0.1.8001 > 127.0.0.1.56572: Flags [R.], seq 0, ack 2778419188, win 0, length 0
03:00:59.860662 IP 127.0.0.1.46022 > 127.0.0.1.8002: Flags [S], seq 2586855167, win 65495, options [mss 65495,sackOK,TS val 2101564717 ecr 0,nop,wscale 7], length 0
03:00:59.860673 IP 127.0.0.1.8002 > 127.0.0.1.46022: Flags [R.], seq 0, ack 2586855168, win 0, length 0
03:00:59.865718 IP 127.0.0.1.46426 > 127.0.0.1.8003: Flags [S], seq 1189902446, win 65495, options [mss 65495,sackOK,TS val 3246991664 ecr 0,nop,wscale 7], length 0
03:00:59.865720 IP 127.0.0.1.8003 > 127.0.0.1.46426: Flags [R.], seq 0, ack 1189902447, win 0, length 0
03:00:59.870270 IP 127.0.0.1.54330 > 127.0.0.1.8004: Flags [S], seq 908470397, win 65495, options [mss 65495,sackOK,TS val 3169991722 ecr 0,nop,wscale 7], length 0
03:00:59.870273 IP 127.0.0.1.8004 > 127.0.0.1.54330: Flags [R.], seq 0, ack 908470398, win 0, length 0
03:00:59.874445 IP 127.0.0.1.36884 > 127.0.0.1.8005: Flags [S], seq 3118826985, win 65495, options [mss 65495,sackOK,TS val 3856527552 ecr 0,nop,wscale 7], length 0
03:00:59.874458 IP 127.0.0.1.8005 > 127.0.0.1.36884: Flags [R.], seq 0, ack 3118826986, win 0, length 0
03:00:59.878227 IP 127.0.0.1.55682 > 127.0.0.1.8006: Flags [S], seq 1340710663, win 65495, options [mss 65495,sackOK,TS val 1548708593 ecr 0,nop,wscale 7], length 0
03:00:59.878229 IP 127.0.0.1.8006 > 127.0.0.1.55682: Flags [R.], seq 0, ack 1340710664, win 0, length 0
03:00:59.881804 IP 127.0.0.1.41640 > 127.0.0.1.8007: Flags [S], seq 3299691626, win 65495, options [mss 65495,sackOK,TS val 2538521367 ecr 0,nop,wscale 7], length 0
03:00:59.881808 IP 127.0.0.1.8007 > 127.0.0.1.41640: Flags [R.], seq 0, ack 3299691627, win 0, length 0
03:00:59.887089 IP 127.0.0.1.39506 > 127.0.0.1.8008: Flags [S], seq 3932955033, win 65495, options [mss 65495,sackOK,TS val 3144793099 ecr 0,nop,wscale 7], length 0
03:00:59.887093 IP 127.0.0.1.8008 > 127.0.0.1.39506: Flags [R.], seq 0, ack 3932955034, win 0, length 0
03:00:59.890285 IP 127.0.0.1.50446 > 127.0.0.1.8009: Flags [S], seq 3426385804, win 65495, options [mss 65495,sackOK,TS val 1367531636 ecr 0,nop,wscale 7], length 0
03:00:59.890286 IP 127.0.0.1.8009 > 127.0.0.1.50446: Flags [R.], seq 0, ack 3426385805, win 0, length 0
03:00:59.893132 IP 127.0.0.1.33996 > 127.0.0.1.8010: Flags [S], seq 4268494174, win 65495, options [mss 65495,sackOK,TS val 73921514 ecr 0,nop,wscale 7], length 0
03:00:59.893133 IP 127.0.0.1.8010 > 127.0.0.1.33996: Flags [R.], seq 0, ack 4268494175, win 0, length 0
03:00:59.895937 IP 127.0.0.1.34898 > 127.0.0.1.8011: Flags [S], seq 2038383820, win 65495, options [mss 65495,sackOK,TS val 864190961 ecr 0,nop,wscale 7], length 0
03:00:59.895938 IP 127.0.0.1.8011 > 127.0.0.1.34898: Flags [R.], seq 0, ack 2038383821, win 0, length 0
03:00:59.898589 IP 127.0.0.1.50894 > 127.0.0.1.8012: Flags [S], seq 2502283523, win 65495, options [mss 65495,sackOK,TS val 2198168861 ecr 0,nop,wscale 7], length 0
03:00:59.898593 IP 127.0.0.1.8012 > 127.0.0.1.50894: Flags [R.], seq 0, ack 2502283524, win 0, length 0
03:00:59.901071 IP 127.0.0.1.60720 > 127.0.0.1.8013: Flags [S], seq 4031536558, win 65495, options [mss 65495,sackOK,TS val 1147546219 ecr 0,nop,wscale 7], length 0
03:00:59.901072 IP 127.0.0.1.8013 > 127.0.0.1.60720: Flags [R.], seq 0, ack 4031536559, win 0, length 0
03:00:59.903545 IP 127.0.0.1.34614 > 127.0.0.1.8014: Flags [S], seq 400352074, win 65495, options [mss 65495,sackOK,TS val 1458275951 ecr 0,nop,wscale 7], length 0
03:00:59.903548 IP 127.0.0.1.8014 > 127.0.0.1.34614: Flags [R.], seq 0, ack 400352075, win 0, length 0
- Source/destination port patterns: 
Source port (host) uses ephemeral port for each connection to destination ports 8000-8014.
- Relevant packet timestamps: 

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