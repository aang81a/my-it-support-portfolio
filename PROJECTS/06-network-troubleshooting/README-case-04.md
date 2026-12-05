# Network Troubleshooting Cases

![Status](https://img.shields.io/badge/Status-In%20Progress...-yellow)
![Focus](https://img.shields.io/badge/Focus-Network%20Troubleshooting-blue)
![OS](https://img.shields.io/badge/OS-Windows%2010%20%7C%2011-0078D4?logo=windows&logoColor=white)

---

## Overview

This section documents Windows network troubleshooting cases based on common first-level IT support scenarios.

The focus is on connectivity issues, IPv4 configuration, DHCP behaviour, command-line diagnostics, and structured troubleshooting documentation.

---

## Covered Cases

| Case | Topic | Status |
|---|---|---|
| Case 01 - No Network Access | Basic network access troubleshooting | Planned |
| Case 02 - DNS Resolution Failure | DNS/name resolution troubleshooting | Planned |
| Case 03 - Shared Folder Access Denied | Shared folder access and permission issue | Planned |
| [Case 04 - IP Misconfiguration Across Multiple Devices](./case-04/case-04-ip-misconfiguration-across-multiple-devices.md) | Wrong static IPv4/DNS configuration, DHCP restore, Ethernet vs Wi-Fi vs mobile hotspot comparison | Completed ✅ |
| [Case 05 - WiFi Authentication Failure](./case-05/wifi-authentication-failure.md) | Initial router setup, Wi-Fi authentication failure, Windows WLAN Report analysis, PSK mismatch diagnosis, and password configuration correction | Completed ✅ |  

---

## Troubleshooting Approach

The troubleshooting process used in these cases is documented here:

- [Troubleshooting Method](../06-network-troubleshooting/diagrams/troubleshooting-method.md)

---

## Skills Demonstrated

- IT troubleshooting and problem analysis  
- Network diagnostics (IP, DNS, connectivity)  
- Root cause identification  
- Structured documentation  
- Basic system and network understanding

---

## Related Documentation

- [Internal Support Note: How to Troubleshoot No Network Access](../04-internal-support-notes/networking/how-to-troubleshoot-no-network-access.md) - quick-reference note for network access troubleshooting

---

## Notes

### Case Structure

#### Each case follows a structured troubleshooting approach:
- Gather information
- Check basic configurations
- Identify root cause
- Apply solution
- Test result
- Document the case

#### Each troubleshooting case includes:

- **Problem** - Description of the issue reported by the user  
- **Environment** - System context (device, operating system, network, domain, etc.)  
- **Diagnosis Steps** - Step-by-step analysis 
- **Root Cause** - Identified reason for the issue
- **Solution** - Actions taken to resolve the problem  
- **Result** - Outcome / verification after applying the fix
- **Screenshots** - Supporting visual evidence (where applicable)
- **Lessons Learned** - Key takeaways from the case
