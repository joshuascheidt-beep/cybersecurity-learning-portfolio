# Windows 11 Vulnerability Assessment and Mitigation with OpenVAS

**Author:** Joshua Scheidt  
**Lab activity:** December 5–7, 2026  
**Assessment and verification scans:** December 6, 2026  
**Purpose:** Personal cybersecurity portfolio; independent home lab supporting continued study.

## Outcome

I built a VirtualBox lab, assessed a Windows 11 target from Kali Linux using OpenVAS, investigated a Low-severity TCP timestamp finding, applied a Windows configuration change, and rescanned the same target. The initial completed scan reported TCP Timestamps Information Disclosure at severity 2.6 with 80% Quality of Detection (QoD). The post-mitigation report no longer contained that finding and showed five informational results, with the highest severity at 0.0 (Log).

This outcome verifies that the specific finding was no longer detected under the tested conditions. It does not establish that the system is free of vulnerabilities.

## Scope and environment

Testing was limited to my own Windows target at 192.168.100.20. No external systems were included.

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Scanner VM | Kali Linux; 8 GB RAM; 4 virtual CPUs |
| Scanner internal interface | eth1; 192.168.100.10/24 |
| Target VM | Windows 11 Enterprise Evaluation; 8 GB RAM; 2 virtual CPUs; 80 GB virtual disk |
| Target internal interface | Ethernet; 192.168.100.20/24 |
| Assessment network | VirtualBox Internal Network named CyberLab |
| Internet access | Separate NAT adapters for setup and updates |
| Scanner interface | Greenbone/OpenVAS at https://127.0.0.1:9392 inside Kali |
| Target name | Windows 11 - CyberLab |
| Task name | Windows 11 Baseline-Scan |
| Scan configuration | Full and fast |
| Port list | All IANA assigned TCP |
| Authentication | Unauthenticated network assessment; no Windows scan credentials configured |

The assessment interfaces shared an internal subnet without a default gateway. Separate NAT interfaces provided Internet access, so the VMs were not fully air-gapped. Windows Defender Firewall remained enabled. A scoped inbound ICMP rule allowed ping requests from the Kali lab address. A standard LabUser account was created separately from the LabAdmin account; Guest Additions and Windows updates were installed during preparation.

## Preparation and connectivity

I confirmed adapter assignments and configured the Windows internal address with Administrator PowerShell:

```powershell
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, MacAddress
Get-NetIPConfiguration
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.100.20 -PrefixLength 24
```

The address was subsequently verified as Preferred with prefix length 24. Repeating New-NetIPAddress after creation produced an already-exists error; verification avoided unnecessary recreation.

The firewall rule used for lab connectivity was:

```powershell
New-NetFirewallRule -DisplayName "CyberLab Ping from Kali" -Direction Inbound -Action Allow -Protocol ICMPv4 -IcmpType 8 -InterfaceAlias "Ethernet" -RemoteAddress 192.168.100.10 -Profile Any
```

From Kali, I checked addressing and reachability:

```bash
ip -br addr
ping -c 4 192.168.100.20
```

Successful ping responses confirmed connectivity before scanning. Initial connectivity problems were resolved before the successful assessment.

## Scanner troubleshooting

### Feed initialization

The initial feed import took an extended period, particularly while PostgreSQL updated SCAP CVSS scores and CVE counts for CPEs. I inspected manager logs and database activity rather than assuming an unchanged browser status meant failure. Feed initialization eventually completed and the Full and fast configuration became available. The displayed feed dates were December 4; this assessment therefore reflects that feed snapshot.

### Interrupted scans

Two initial attempts transitioned from Running to Interrupted. The manager log recorded the transitions without identifying the underlying cause. The scanner wrapper log included an Invalid target value message, but the target UI confirmed that the included host was correctly set to 192.168.100.20. The OpenVAS scanner log supplied the actionable error:

```text
set_socket: failed to open ICMPV4 socket: Operation not permitted
start_alive_detection: Boreas could not initialise alive detection
```

I inspected the service and executable capabilities:

```bash
sudo tail -n 50 /var/log/gvm/ospd-openvas.log
sudo tail -n 60 /var/log/gvm/openvas.log
systemctl cat ospd-openvas
getcap /usr/sbin/openvas
```

The service ran as _gvm, and getcap initially returned no capabilities for the executable. I applied network capabilities and verified the result:

```bash
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/openvas
getcap /usr/sbin/openvas
```

Verification returned:

```text
/usr/sbin/openvas cap_net_admin,cap_net_raw=eip
```

The following scan successfully discovered one live host and started vulnerability testing against 192.168.100.20. This linked the original interruption to scanner-side permissions rather than a need to disable the target firewall. The capability change is recorded as troubleshooting performed in this lab, not a universal installation instruction.

## Baseline finding

| Field | Observed value |
|---|---|
| Finding | TCP Timestamps Information Disclosure |
| Target | 192.168.100.20 |
| Location | general/tcp |
| Severity | 2.6 — Low |
| QoD | 80% |
| VT OID | 1.3.6.1.4.1.25623.1.0.80091 |
| Initial report ID | 5db46e79-a2aa-48c7-aa53-dde6d873aa87 |

The report identified TCP timestamp responses and described possible estimation of remote host uptime as the impact. It showed two timestamp values collected roughly one second apart: 8405924 and 8407409. The finding was an information-disclosure observation, not evidence of compromise.

The baseline summary displayed zero Critical, High, or Medium findings and one Low finding under its current severity and QoD filters.

## Mitigation

In Administrator PowerShell on the Windows target, I checked the TCP global configuration:

```powershell
netsh int tcp show global
```

The timestamp setting was reported as allowed. Following the report's Windows mitigation guidance, I changed it and verified the setting:

```powershell
netsh int tcp set global timestamps=disabled
netsh int tcp show global
```

The user-visible verification showed RFC 1323 Timestamps as disabled. The report also included a caveat about Windows timestamp behavior, making a network rescan necessary rather than treating the configuration output alone as proof of mitigation.

## Rescan and validation

I reran the existing task against the same Windows address with the same scan configuration. The report completed successfully, recorded one scanned host, and showed zero error messages.

| Evidence | Baseline | Post-mitigation |
|---|---|---|
| Task completion | Done | Done |
| Highest reported severity | 2.6 — Low | 0.0 — Log |
| TCP timestamp finding | Present; QoD 80% | Not detected in the reviewed report |
| Results review | One Low result under original filter | Five results after clearing display filters; highest was informational |

The post-mitigation report ID was e0694250-a3a6-4ad5-b508-bf30ce600978. Its displayed scan interval was December 6, 2026, 18:54–19:07 UTC, approximately 13 minutes.

Initially, the Results tab displayed 0 of 5 because log results were excluded and minimum QoD was 70%. I cleared the display filters inside the specific report. The resulting list displayed 1–5 of 5, sorted by descending severity, with 0.0 (Log) at the top. Visible informational entries included OS Detection Consolidation and Reporting, Traceroute, and Unknown OS and Service Banner Reporting at 7680/tcp. The names of the other two entries were not captured in the reviewed screenshot and are not inferred here.

The global Results page retained the baseline timestamp entry. I distinguished that historical aggregate view from the newest report before judging the mitigation result.

## Evidence register

This write-up is based on screenshots and command outcomes reviewed during the lab. Exported scan report files were described as saved by the operator but were not supplied for direct file analysis when this write-up was prepared.

| Screenshot | Evidence |
|---|---|
| image(20261206-182422).webp | OpenVAS socket permission error |
| image(20261206-182532).webp | ospd-openvas service configuration |
| image(20261206-183141).webp | Applied capabilities and successful host discovery |
| image(20261206-184710).webp | Baseline completed report summary |
| image(20261206-185034).webp | Timestamp detection details and VT OID |
| image(20261206-185129).webp | Scanner-provided mitigation guidance |
| image(20261206-190845).webp | Completed post-mitigation report; one host; no errors |
| image(20261206-191107).webp | Filtered report showing 0 of 5 results |
| image(20261207-215918).webp | Cleared-filter rescan results; highest severity 0.0 |

## Lessons learned and assessment limits

I practiced building an assessment environment, validating network reachability, reading several layers of scanner logs, identifying a permission failure, interpreting a finding, applying a targeted configuration change, and verifying the result with a second scan. Clearing result filters and checking the correct report were essential to interpreting the evidence accurately.

This was a single-host, unauthenticated network assessment using the selected TCP port list and available vulnerability feed. It did not include authenticated patch inventory, a comprehensive configuration audit, a full UDP assessment, exploitation, or proof of overall system security. A future authenticated assessment could extend visibility beyond externally observable services.

## Portfolio summary

Built a VirtualBox lab with Kali Linux and Windows 11, performed an OpenVAS baseline assessment, resolved scanner raw-socket permission failures through log analysis, mitigated a Low-severity TCP timestamp disclosure finding, and validated the change through a completed rescan and report comparison.
## Lab Screenshots

## Lab Screenshots

### Baseline Scan
![Completed baseline scan showing severity 2.6 Low](images/openvas-lab/Baseline%20Scan%20Done.png)

### Finding Details
![TCP timestamps information disclosure finding](images/openvas-lab/Baseline%20Scan%20Details.png)

### Recommended Mitigation
![OpenVAS recommended Windows mitigation](images/openvas-lab/Baseline%20Scan%20Solution.png)

### Post-Mitigation Results
![Verification scan showing informational results](images/openvas-lab/Windows11-Post-Mitigation.png)
