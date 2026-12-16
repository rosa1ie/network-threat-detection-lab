# Detection Hypothesis 001 — Potential TCP Network Service Discovery

## 1. Objective
Design and validate a behavioral detection hypothesis for sequential TCP port probing.

## 2. MITRE ATT&CK Mapping
- Tactic: Discovery
- Technique: T1046 — Network Service Discovery

## 3. Data Source
- Capture file: port-probing_121326.pcap
- Capture interface: lo
- Traffic generator: curl
- Source and destination: 127.0.0.1
- Data fields: timestamp, source IP, destination IP, destination port, TCP flags

## 4. Detection Hypothesis
A single source attempting connections to 10 or more distinct TCP destination ports on the same destination IP within 60 seconds may indicate network service discovery.

## 5. Detection Logic
- Event filter: Initial TCP SYN (SYN=1, ACK=0)
- Group by: Source IP, Destination IP
- Feature: Distinct destination ports
- Window: Sliding 60 seconds
- Threshold: >=10
- Expected output: Potential Network Service Discovery alert

## 6. Observed Evidence
### Baseline
- Isolated refusal: 1 unique port (8001), manual no-alert evaluation
- Successful HTTP control: 1 unique port (8000), manual no-alert evaluation
- Sequential sweep: 15 unique ports (8000–8014), manual expected alert

### Sequential Sweep
- Connection attempts: successful connection on 8000, connection refused on 8001-8014
- Unique destination ports: 8000-8014
- Sweep duration: 65.977 ms
- Detection result: Alert - threshold satisfied by manual evaluation.

## 7. Validation Matrix
| Test | Expected | Observed / Evaluated | Status |
|---|---|---|---|
| Isolated refusal | No alert | 1 distinct port | Manual pass |
| Sequential sweep | Alert | 15 distinct ports | Manual pass |
| 15 attempts to same port | No alert | Not tested | Pending |
| 9 unique ports within 60s | No alert | Not tested | Pending |
| 10 unique ports within 60s | Alert | Not tested | Pending |
| Slow 15-port scan | No alert* | Not tested | Pending |

## 8. False Positive Analysis
- Authorized vulnerability scanners: Benign activity can trigger. Improvement: Scanner inventory, approval correlation
- Monitoring systems: Automated health checks across multiple service ports may exceed the threshold. Improvement: Establish normal monitoring behavior.
- Other legitimate workflows: 
Infrastructure discovery tools: Automated asset and service discovery may resemble unauthorized probing. Improvement: Correlate with approved tools and asset inventory.
Administrative troubleshooting: System administrators may test multiple service ports. Improvement: Correlate with host process telemetry and maintenance records.

## 9. False Negative Analysis
- Slow scanning: 60-sec window may miss it. Possible improvement: Longer time windows
- Traffic visibility gaps: Some SYN packets are never observed. Possible improvement: Sensor health monitoring.
- Other limitations: 
UDP scanning: TCP-only rule misses it. Possible improvement: Separate UDP detection.
- Distributed scanning: Source-based grouping can miss coordination. Improvement: Cross-source correlation

## 10. Assessment
### Observed facts
- The baseline involved two distinct TCP destination ports.
- The sequential sweep targeted 15 distinct TCP destination ports within 65.977 ms.
- Port 8000 accepted connections, while ports 8001–8014 refused connections.
- Only the sequential sweep satisfied the proposed detection threshold when the two scenarios were evaluated independently.

### Interpretation
The sequential multi-port probing behavior is consistent with TCP network service discovery. The proposed detection logic distinguishes the observed baseline from the controlled port sweep.
However, this behavior alone does not establish malicious intent.

### Confidence and limitations
- Confidence in threshold evaluation: High for the two manually evaluated scenarios.
- Confidence in malicious intent: Low based on network behavior alone.
- Production detection effectiveness: Not yet established.

Validation is limited to controlled loopback traffic, a small dataset, and manual evaluation. Additional testing in realistic network environments is required.

## 11. Recommended Improvements
- Correlate alerts with host process telemetry and asset context.
- Correlate activity with approved scanning and maintenance schedules.
- Validate the threshold against larger benign and test datasets.
- Evaluate alternative thresholds and time windows.
- Test boundary conditions, repeated connections, and scanning variations.
- Validate detection accuracy using labeled traffic and measure false positive and false negative rates.

## 12. Next Steps
- Implement the detection hypothesis in an executable Python analyzer.
- Complete the remaining validation scenarios.
- Validate detection against traffic between separate network hosts.
- Evaluate platform-specific implementations using Zeek, Suricata, and Splunk.
- Document detection results, limitations, and tuning decisions.