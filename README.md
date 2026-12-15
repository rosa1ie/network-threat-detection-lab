# Network Threat Detection Lab

## Overview

A hands-on network security engineering project focused on TCP packet analysis, Linux network troubleshooting, and behavioral detection design.

**Status:** Portfolio v0.1 — automated detection pending.

## Technical Stack

- macOS / Ubuntu Server ARM64 / UTM
- Wireshark / tcpdump
- Python / curl
- Linux iproute2 / ss / dig
- MITRE ATT&CK T1046
- Git / GitHub

## Investigations

### 001 — TCP Connection Analysis
Investigated successful TCP connections, refused connections, sequence numbers and HTTP behavior.

[Investigation 001 — TCP Analysis](reports/120526.md)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/images/tcp-handshake.png"
           alt="TCP Three-Way Handshake"
           width="100%">
      <br>
      <b>Successful TCP Connection</b>
    </td>
    <td align="center" width="50%">
      <img src="./assets/images/connection-refused.png"
           alt="TCP Connection Refusal"
           width="100%">
      <br>
      <b>TCP Connection Refusal</b>
    </td>
  </tr>
</table>

### 002 — Controlled Port Probing
Compared isolated connection refusal with sequential probing across TCP ports 8000–8014.

[Investigation 002 — Port Probing](reports/port-probing_121226.md)

## Detection Hypothesis 001

Detect potential network service discovery when a single source attempts connections to 10 or more unique TCP destination ports on the same host within 60 seconds.

**Validation status:** Manual evaluation only; executable detection and full testing pending.

[Detection Hypothesis 001](notes/detection-hypothesis_121326.md)

## Linux Network Troubleshooting

[Linux Network Baseline](notes/linux-network-baseline_121026.md)

## Limitations

- Controlled loopback traffic, not production telemetry.
- Network behavior alone does not establish malicious intent.
- Production false-positive rates and detection performance are not established.

## Next Steps

- Python detection analyzer
- Automated validation tests
- Zeek / Suricata integration
- SIEM correlation

## Ethical Scope

All traffic was generated within an authorized local lab.