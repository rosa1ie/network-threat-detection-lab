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
Host-level socket inspection should be performed separately for TCP/8000 and TCP/8001. A listening socket on port 8000 supports the successful connection observation, while the absence of a listener on port 8001 would support the connection-refusal hypothesis. Socket-state observations must also be associated with the time at which the commands were executed.

[Investigation 001 — TCP Analysis](reports/120526.md)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/images/tcp-handshake.png">
      <br>
      <b>Successful TCP Connection</b>
    </td>
    <td align="center" width="50%">
      <img src="./docs/images/connection-refused.png">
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

## Reproduction

This project uses a controlled Ubuntu Linux loopback environment.

### 1. Start a local HTTP server

python3 -m http.server 8000 --bind 127.0.0.1

### 2. Capture local TCP traffic

sudo tcpdump -i lo -nn -s 0 \
  -w local-probing.pcap \
  'tcp and portrange 8000-8014'

### 3. Generate controlled connection attempts

for port in $(seq 8000 8014); do
  curl --noproxy '*' -s --max-time 2 \
    "http://127.0.0.1:$port/" > /dev/null
done

### 4. Analyze the capture

tcpdump -nn -r local-probing.pcap \
  'tcp[13] & 0x12 == 0x02'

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