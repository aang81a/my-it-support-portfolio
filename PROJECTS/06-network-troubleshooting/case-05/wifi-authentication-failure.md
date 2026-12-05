# Case 05: Wi-Fi Authentication Failure During Initial Router Setup

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Case](https://img.shields.io/badge/Case-Wi--Fi%20Authentication-blue)
![Skill](https://img.shields.io/badge/Skill-WLAN%20Troubleshooting-blue)
![Tool](https://img.shields.io/badge/Tool-Windows%20WLAN%20Report-black)

---

## Overview

This case documents a real Wi-Fi authentication issue encountered during the initial setup of a new home internet connection.

After configuring a TP-Link router and replacing the factory Wi-Fi credentials with a custom network name and password, wireless connectivity could not be established on multiple devices.

The troubleshooting process focused on verifying wireless network availability, examining client-side network configuration, analysing Windows WLAN diagnostic events, and accessing the router through an alternative wired connection.

The root cause was identified in the router's saved wireless security configuration.

---

## Test Environment and Devices

| Component | Specification / Purpose |
|---|---|
| Internet connection | Sky Fiber |
| Router | TP-Link HB210 Pro, BE3600 Wi-Fi 7 |
| Laptop | HP Pavilion, Windows 11 |
| Laptop Wi-Fi adapter | Intel Wi-Fi 6 AX201 |
| Smartphone | Redmi 13 |
| Second computer | HP All-in-One (PC3) |
| Wireless security | WPA2-Personal, AES-CCMP |
| Router management address | `192.168.88.1` |
| Alternative connection | Ethernet |
| Temporary internet access | Mobile hotspot |

---

## Tools and Settings Used

- Windows Command Prompt (`cmd`)
- Windows PowerShell
- Windows WLAN Report
- `netsh wlan` commands
- `ipconfig /all`
- `ping`
- `nslookup`
- `Test-NetConnection`
- Router web administration interface
- Ethernet connection

---

## Problem

During the initial router configuration, the factory SSID `TP-Link_A0F0` was changed to a custom wireless network name, and a new Wi-Fi password was configured.

After saving the changes, the wireless network remained visible, but the laptop and smartphone could not establish a connection.

The router was restarted, but the issue persisted.

The investigation needed to determine whether the failure was caused by wireless network availability, the Windows client, IP configuration, or authentication settings.

---

## Step 1: Verify Wi-Fi Adapter Status

The first diagnostic check focused on whether the laptop's wireless adapter was enabled and available.

The following command was used:

```cmd
netsh wlan show interfaces
```

The wireless adapter was detected and operational.

This indicated that the problem was not simply caused by a disabled or missing Wi-Fi adapter.

---

## Step 2: Check Wireless Network Availability

To verify whether the router was broadcasting the configured wireless network, the available access points were examined using:

```cmd
netsh wlan show networks mode=bssid
```

The configured SSID was detected on both frequency bands.

| Parameter | Result |
|---|---|
| Authentication | WPA2-Personal |
| Encryption | CCMP |
| Radio type | 802.11be |
| 2.4 GHz signal strength | 93% |
| 2.4 GHz channel | 1 |
| 5 GHz signal strength | 88% |
| 5 GHz channel | 40 |

The results confirmed that the wireless network was visible and that the signal strength was sufficient for establishing a connection.

The issue therefore required further investigation beyond basic network discovery and signal availability.

---

## Step 3: Check Saved Wireless Profiles

The Windows wireless profiles were examined using:

```cmd
netsh wlan show profiles
```

The original TP-Link wireless profile was present, but the newly configured network profile had not been saved successfully.

This was consistent with the unsuccessful connection attempts and indicated that the client had not established a working connection to the new wireless network.

---

## Step 4: Examine IP Configuration and Connectivity

The laptop's network configuration was examined using:

```cmd
ipconfig /all
```

The diagnostic checks did not show an active connection to the newly configured router network with a usable IPv4 configuration and default gateway.

Additional connectivity tests were performed:

| Command | Purpose | Observed Result |
|---|---|---|
| `ping 1.1.1.1` | Test external IP connectivity | Request timed out / Destination host unreachable |
| `nslookup google.com` | Test DNS resolution | Failed during the affected connection state |
| `Test-NetConnection google.com -Port 443` | Test TCP connectivity on HTTPS port | Successful through the mobile hotspot, not the affected router |

The results helped distinguish between connectivity provided by the temporary mobile hotspot and connectivity through the newly installed router.

Because the laptop had not established a working Wi-Fi connection to the router, external IP and DNS tests could not independently identify the root cause.

Further investigation of the wireless connection and authentication process was required.

---

## Step 5: Generate and Analyse the Windows WLAN Report

The built-in Windows wireless diagnostic report was generated using an elevated Command Prompt:

```cmd
netsh wlan show wlanreport
```

The report was available at:

```text
C:\ProgramData\Microsoft\Windows\WlanReport\wlan-report-latest.html
```

The WLAN Report provides wireless connection history, connection failures, adapter information, security events, and disconnect reasons.

### Connection Failure Summary

![WLAN Session Summary](./screenshots/01-wlan-session-summary.png)  

The generated report recorded:

| Session Status | Count |
|---|---:|
| Successful sessions | 2 |
| Failed sessions | 22 |
| Warnings | 26 |

These figures cover all wireless sessions included in the three-day report, not exclusively the affected router network.

### WLAN AutoConfig Events

![Wireless Security Events](./screenshots/02-wireless-security-events.png)  

![WLAN Connection Failure](./screenshots/03-wlan-connection-failure.png)  

The affected network showed repeated wireless security events.

| Event ID | Description | Diagnostic Significance |
|---|---|---|
| `11010` | Wireless security started | Authentication/security processing initiated |
| `11004` | Wireless security stopped | Security processing terminated |
| `8002` | WLAN AutoConfig failed to connect | Connection attempt unsuccessful |

The repeated connection failures indicated that the wireless connection process was not completing successfully.

### Security Diagnostic Hint

![Repeated Authentication Issue](./screenshots/04-repeated-authentication-issue.png)  

Further examination of the original WLAN Report data identified the following diagnostic message:

```text
Security Hint: PSK mismatch suspected
```

The message appeared repeatedly in connection with the affected network.

PSK stands for **Pre-Shared Key**, the shared credential used for WPA2-Personal authentication.

A suspected PSK mismatch suggested that the wireless credentials used during authentication did not match the security configuration expected by the access point.

This was a strong diagnostic indicator of an authentication problem, but it did not by itself establish exactly where the credential mismatch originated.

The router's saved wireless security configuration therefore needed to be inspected.

---

## Step 6: Compare the Problem Across Devices

Wireless connectivity had also failed on the smartphone.

A second Windows computer, HP All-in-One (PC3), was used to investigate the connection further.

The wireless connection was unsuccessful on this device as well.

Since multiple independent clients were affected, the investigation focused on a configuration shared by those devices, particularly the router's wireless authentication settings.

A wired connection was selected to access the router without relying on the failing Wi-Fi connection.

---

## Step 7: Access the Router Through Ethernet

The HP All-in-One was connected directly to the TP-Link router using an Ethernet cable.

The router's web administration interface was opened in a browser:

```text
http://192.168.88.1
```

The wired connection provided access to the router management interface despite the wireless connection problem.

The wireless network settings and saved password were then inspected.

This alternative access method made it possible to examine the router-side configuration directly.

---

## Step 8: Identify the Root Cause

Inspection of the router's wireless settings revealed that the **first character of the newly configured Wi-Fi password was missing**.

The password had originally been entered while its characters were masked. The entered value was not checked before saving the configuration.

As a result, the password stored in the router differed from the intended password entered on the client devices.

### Root Cause

**Incorrect Wi-Fi pre-shared key saved during the initial router configuration.**

The router was broadcasting the configured wireless network, but the clients could not complete authentication using the intended password.

The discovery of the missing character confirmed the credential configuration error indicated by the earlier WLAN diagnostic findings.

---

## Step 9: Correct the Wireless Configuration

The saved Wi-Fi password was corrected through the router's administration interface.

The client devices were then able to connect to the wireless network using the correct credentials.

The issue was resolved without requiring:

- Router factory reset
- Wi-Fi adapter driver replacement
- Windows network reset
- Manual IPv4 or DNS reconfiguration

The solution addressed the actual configuration error rather than making unnecessary changes to otherwise functioning components.

---

## Step 10: Verify Wireless Connectivity

After correcting the password, wireless internet access was restored.

The Ethernet cable was disconnected from the second computer, and internet connectivity continued to work wirelessly.

### Verification Summary

| Verification | Result |
|---|---|
| Wi-Fi authentication | Successful |
| Wireless internet access | Restored |
| Operation without Ethernet | Confirmed |
| User confirmation | Completed |
| Post-resolution command-line connectivity tests | Not documented |

The successful operation of the wireless network confirmed that the password correction resolved the reported connection problem.

---

## Solution Applied

The wireless connection failure was resolved by correcting the password stored in the router's Wi-Fi security configuration.

**Initial router configuration → Wi-Fi authentication failure → Wireless diagnostics → Suspected PSK mismatch → Ethernet-based router access → Incorrect saved password identified → Password corrected → Wireless connectivity restored**

---

## Skills Demonstrated

- Initial wireless router setup and configuration
- Windows Wi-Fi adapter diagnostics
- Wireless network discovery and signal analysis
- WLAN profile inspection
- IPv4 and connectivity troubleshooting
- Windows WLAN Report generation and analysis
- WLAN AutoConfig event interpretation
- WPA2-Personal authentication troubleshooting
- PSK mismatch investigation
- Cross-device problem isolation
- Ethernet-based router administration
- Root cause identification
- Configuration correction and functional verification
- Structured IT Support troubleshooting documentation

---

## Lessons Learned

- A visible Wi-Fi network with a strong signal does not guarantee successful authentication.
- Connection failures affecting multiple devices can indicate a shared network configuration problem.
- The Windows WLAN Report can reveal authentication-related diagnostic information that is not visible in standard Windows network settings.
- A suspected PSK mismatch should lead to verification of the credentials stored on both the client and access point.
- Wired Ethernet access provides an alternative management path when wireless connectivity is unavailable.
- Password values should be verified before saving changes, particularly when the entry field masks the characters.
- Troubleshooting should focus on identifying the root cause before applying resets or replacing drivers and hardware.
