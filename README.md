# Windows-Firewall-Lab

## Overview

This lab demonstrates how to configure and manage firewall rules in a Windows Server environment.

## Tasks

- Created inbound rules to block ICMP (Ping)
- Blocked SMB port (445)
- Tested connectivity restrictions
- Configured allow rules to restore access

## Troubleshooting

### Issue: Ping Still Working After Creating Block Rule

During testing, the ping command was still working even after creating a firewall rule to block ICMP traffic.

### Root Cause

Windows Firewall has predefined rules that allow ICMP (Ping), specifically:

File and Printer Sharing (Echo Request - ICMPv4-In)

Some of these rules were still enabled (especially the ones applied to "All" profiles), which override custom blocking rules.

### Solution

- Navigated to Inbound Rules in Windows Firewall
- Searched for "Echo Request"
- Disabled all rules named:
- File and Printer Sharing (Echo Request - ICMPv4-In)

- Ensured rules for all profiles (Domain, Private, Public, and All) were disabled

### Result

Ping requests were successfully blocked, confirming correct firewall configuration.

## Screenshots

### Firewall Console
![Firewall](firewall-console.png)

### Block Ping Rule
![Block Ping](block-ping-rule.png)

### Echo Request Rules Disabled
![Echo Disabled](echo-request-disabled.png)

### Ping Test (Failed)
![Ping Failed](ping-failed.png)

### Block SMB Rule
![Block SMB](block-smb-rule.png)

### Access Denied Test
![Access Denied](access-denied.png)
