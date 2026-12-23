# Investigating Metasploit Activity with Windows Event Logs

I reviewed evidence from my ISSC262 Red and Blue Team Security lab to investigate repeated session closures. I exported and examined 686 Defender events and 2,778 Application events, then compared relevant records with my original screenshots.

The Application log contained 14 error events involving install_client executables on December 15, 2026. One occurred at 15:57:30 UTC—approximately 12 seconds before the Kali screenshot’s capture time, assuming its Eastern timezone setting was unchanged.

These records establish application crashes and a possible timing correlation. They do not establish the underlying cause or connect every crash to a specific session closure. The exported Defender log contained no Event ID 1116 or 1117 records establishing detection or remediation.

An important limitation was system identification: the lab interface displayed AttackWindows01, while relevant events recorded TargetWindows04. I preserved that distinction rather than assuming the names represented separate systems.

This investigation strengthened my skills in evidence preservation, event filtering, timestamp comparison, and reporting conclusions without overstating what the evidence proves.

## Supporting Evidence

![Application Error 1000 for install_client(5).exe](metasploit-application-error.png)

Windows recorded this application error on December 15, 2026, at 7:57:30 AM Pacific. The lab interface identifies the selected VM as AttackWindows01, while the event records TargetWindows04 as the computer name.
