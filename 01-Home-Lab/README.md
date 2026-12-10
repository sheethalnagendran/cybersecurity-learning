# Cybersecurity Home Lab

## Overview

This project documents the setup and configuration of a virtual cybersecurity home lab designed for learning security monitoring, endpoint detection, log analysis and SOC operations.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| SIEM Platform | Wazuh |
| Server OS | Ubuntu Server 24.04.5 LTS |
| Endpoint OS | Windows 11 Home |
| Endpoint Monitoring | Sysmon and Wazuh Agent |
| Network | VirtualBox NAT Network |

## Lab Architecture

The environment consists of an Ubuntu-based Wazuh server monitoring a Windows 11 endpoint through the Wazuh Agent.

## Implementation

- [x] VirtualBox setup
- [x] Ubuntu Server installation
- [x] Windows 11 installation
- [x] Sysmon installation
- [x] Wazuh all-in-one installation
- [x] Wazuh Agent deployment
- [x] Endpoint connection verified
- [ ] Windows security assessment
- [ ] Security event investigation
- [ ] Additional detection exercises

## Purpose

To develop practical skills in SIEM administration, endpoint monitoring, security event analysis and incident investigation.
