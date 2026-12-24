# Service Discovery and Firewall Validation with Nmap, Metasploit, and Wireshark

## Overview

I compared Windows TCP listeners with their accessibility from a Kali Linux VM. Using Nmap, a Metasploit TCP scanner, Wireshark, and Windows Firewall logs, I verified how a narrowly scoped firewall rule changed access to one listening port.

The main finding: a service can be listening locally while the host firewall prevents remote connections.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Virtualization | Oracle VirtualBox |
| Network | Isolated internal lab network |
| Kali Linux | 192.168.100.10/24 |
| Windows 11 | 192.168.100.20/24 |
| Windows network profile | Public |
| Windows Firewall | Enabled |
| Firewall logging | Allowed and blocked traffic enabled |
| TCP ports tested | 135, 139, 445, 5040 |

I created Before-Service-Discovery-Lab snapshots before testing. Kali showed only a route to the lab subnet, with its other network interface down.

## Objective

Determine whether locally listening Windows ports were remotely accessible, allow one port from a specific source, compare independent observations, and verify that the original filtering returned after disabling the temporary rule.

## Local Listener Inventory

I used PowerShell to identify listening ports and their owning processes.

| TCP port | Observed process | Supporting service information |
| --- | --- | --- |
| 135 | svchost, PID 428 | RpcEptMapper and RpcSs shared this process |
| 139 | System, PID 4 | System-owned listener |
| 445 | System, PID 4 | System-owned listener |
| 5040 | svchost, PID 4708 | CDPSvc ran in this process |

The process and service inventory associated port 5040 with the Connected Devices Platform Service. The remote connectivity checks did not independently identify its application protocol.

Process IDs reflect this lab session and may change after a restart.

## Baseline Findings

Nmap tested the four selected TCP ports on the Windows VM.

All four returned filtered with the reason no-response. Windows Firewall logs recorded matching DROP TCP entries from 192.168.100.10 to 192.168.100.20.

This established that the ports were listening locally but the tested connections were being dropped by the Windows firewall.

Nmap's service labels were port-based names, not confirmed application identities.

## Controlled Firewall Change

I created a temporary inbound allow rule named Lab-Allow-Kali-5040 with the following scope:

| Setting | Value |
| --- | --- |
| Protocol | TCP |
| Local port | 5040 |
| Local address | 192.168.100.20 |
| Remote address | 192.168.100.10 |
| Profile | Public |
| Action | Allow |

Windows Firewall remained enabled throughout testing.

After enabling the rule, Nmap reported port 5040 as open with the reason syn-ack. Ports 135, 139, and 445 remained filtered.

Wireshark recorded the TCP handshake on port 5040, followed by a reset from Kali. Windows Firewall logged ALLOW TCP for destination port 5040 at 15:31:19 local time, while recording drops for the other tested ports.

## Metasploit Comparison

I used Metasploit's auxiliary/scanner/portscan/tcp module to perform a TCP connectivity comparison against the same Windows VM and four ports.

Metasploit reported:

    192.168.100.20:5040 - TCP OPEN

Wireshark independently showed a SYN, SYN/ACK, and ACK for port 5040, followed by a FIN/ACK from Kali. The other tested ports showed unanswered connection attempts and retransmissions.

The Metasploit result agreed with Nmap about port 5040 being accessible. This check established TCP connectivity; it did not establish a vulnerability or identify the application protocol.

## Restoration and Verification

I disabled Lab-Allow-Kali-5040 and verified that its Enabled property was False.

I repeated the Nmap check. All four ports returned filtered again, including port 5040.

Windows Firewall logs recorded DROP TCP entries for all four destination ports during the restored checks at 15:46:48–15:46:49 and 15:47:02–15:47:03 local time.

## Results

| Phase | TCP 135, 139, 445 | TCP 5040 | Supporting evidence |
| --- | --- | --- | --- |
| Baseline | Filtered | Filtered | Nmap and Windows DROP logs |
| Temporary allow enabled | Filtered | Open | Nmap, Metasploit, Wireshark, and Windows ALLOW log |
| Temporary allow disabled | Filtered | Filtered | Nmap and Windows DROP logs |

## Evidence and Time Correlation

I saved Nmap output for the baseline, allowed, and restored phases, recorded the Metasploit console output, and saved packet captures for comparison.

Confirmed evidence filenames included:

- baseline-ports.txt
- allowed-5040.txt
- restored-ports.txt
- metasploit-tcp-check.txt
- allowed-5040.pcapng
- Metasploit-tcp-check.pcapng
- service-discovery-firewall.log

I preserved an 8,781-byte copy of the Windows Firewall log on the Windows VM desktop.

Windows used UTC+8, while Kali used UTC−5. I accounted for the 13-hour difference when comparing timestamps. For example, the Nmap check at approximately 02:31 on Kali corresponded to the Windows firewall entry at 15:31.

## Lessons Learned

- Local listening status and remote accessibility describe different conditions.
- Firewall logs help explain unanswered connection attempts.
- A rule restricted to one source, destination, port, and profile allows a controlled comparison.
- Independent tools can agree on connectivity while showing different connection-closing behavior.
- Disabling a temporary rule should be followed by verification that the original filtering has returned.

## Scope and Limitations

This lab tested four TCP ports between two personal VMs on an isolated training network. It did not assess UDP, other hosts, application vulnerabilities, or the overall security of either system.

A filtered result alone does not identify the cause. In this lab, matching Windows Firewall DROP entries supported the conclusion that the host firewall blocked the tested traffic.

The temporary allow rule remained disabled after verification. Windows Firewall and traffic logging remained enabled.

## Supporting Screenshots

### Local Listeners and Service Mapping

![Windows TCP listeners, owning processes, and associated services](service-local-listeners.png)

### Baseline: All Four Ports Filtered

![Nmap baseline showing ports 135, 139, 445, and 5040 filtered](service-baseline-nmap.webp)

### Temporary Allow: Port 5040 Open

![Nmap showing port 5040 open while the other tested ports remain filtered](service-allowed-nmap.webp)

![Wireshark showing the TCP handshake on port 5040](service-allowed-wireshark.webp)

### Metasploit Connectivity Comparison

![Metasploit TCP scanner reporting port 5040 open](service-metasploit-result.webp)

![Wireshark showing the Metasploit TCP connection and unanswered attempts to other ports](service-metasploit-wireshark.webp)

### Original Filtering Restored

![Nmap showing all four ports filtered after disabling the temporary allow rule](service-restored-nmap.webp)

![Windows Firewall rule disabled and DROP entries confirming restored filtering](service-restored-firewall-log.png)
