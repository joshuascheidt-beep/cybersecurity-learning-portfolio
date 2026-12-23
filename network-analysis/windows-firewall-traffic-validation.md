# Windows Firewall Traffic Validation with Wireshark

## Overview

I tested a Windows Firewall rule in my personal VirtualBox lab by comparing ICMP traffic before, during, and after a controlled configuration change. I used Wireshark captures and Windows Firewall logs to verify the results.

## Lab Environment

| System | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.100.10/24 | Generate ping requests and capture traffic |
| Windows 11 | 192.168.100.20/24 | Apply the firewall rule and record traffic decisions |

Both VMs used the VirtualBox internal network named CyberLab. Their NAT connections were disconnected during testing. I created baseline snapshots named `Before-Firewall-Traffic-Lab`.

## Baseline

I confirmed the Windows network used the Public profile and that Windows Firewall was enabled. I enabled logging for allowed and blocked traffic:

```powershell
Set-NetFirewallProfile -Profile Public -LogAllowed True -LogBlocked True
```

On Kali, I captured traffic on eth1 while sending four ping requests:

```bash
ping -c 4 192.168.100.20
```

Wireshark showed four echo requests and four replies. Windows Firewall logged the incoming requests as ALLOW.

## Controlled Firewall Change

I created an inbound rule on Windows that blocked ICMPv4 echo requests specifically from Kali:

```powershell
New-NetFirewallRule -DisplayName "Lab-Block-Kali-Ping" -Direction Inbound -Action Block -Protocol ICMPv4 -IcmpType 8 -RemoteAddress 192.168.100.10 -Profile Public
```

I repeated the four-request ping test while capturing traffic. Wireshark showed four echo requests without replies. Windows Firewall recorded four matching DROP entries.

Windows continued answering ARP requests during this test, helping distinguish the ICMP block from a disconnected VM.

## Restoration and Verification

I disabled the test rule:

```powershell
Disable-NetFirewallRule -DisplayName "Lab-Block-Kali-Ping"
```

After repeating the test, Wireshark again showed four requests and four replies. Windows Firewall logged the requests as ALLOW. I also verified that the test rule's Enabled property was False.

## Results

| Phase | Echo Requests | Echo Replies | Firewall Log |
|---|---:|---:|---|
| Baseline | 4 | 4 | ALLOW |
| Block rule enabled | 4 | 0 | DROP |
| Block rule disabled | 4 | 4 | ALLOW |

The blocked requests were logged at 03:22:35–03:22:38 on December 24, 2026. The restored requests were logged at 03:27:17–03:27:20.

Windows used China Standard Time (UTC+8), while Kali used Eastern Standard Time (UTC−5). The Windows log identified its timestamps as local time. I accounted for the 13-hour timezone difference when comparing evidence.

## Evidence Files

Evidence collected for this lab included:

- `baseline-ping.pcapng`
- `blocked-ping.pcapng`
- `restored-ping.pcapng`
- Windows Firewall log
- Screenshots of packet captures, firewall settings, and log entries

## Lessons Learned and Limits

I practiced packet capture, firewall logging, narrowly scoped rule creation, and verification after restoring a configuration. Comparing host logs with packet captures provided stronger evidence than relying on unanswered pings alone.

This test validated one source-specific ICMPv4 rule on the Public profile. It did not assess TCP or UDP filtering, other sources, or the overall security of either VM.

The test rule remained disabled after verification. Windows Firewall and Public-profile traffic logging remained enabled.

## Supporting Screenshots

### Baseline: Ping Allowed
![Four ping requests and four replies](firewall-baseline.webp)

### Block Rule Enabled
![Four ping requests without replies](firewall-blocked.webp)

### Connectivity Restored
![Four ping requests and four replies after disabling the rule](firewall-restored.webp)

### Firewall Log Verification
![Disabled test rule and ALLOW, DROP, and restored ALLOW log entries](firewall-log-verification.webp)
