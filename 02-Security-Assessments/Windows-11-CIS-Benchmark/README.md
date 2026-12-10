# Windows 11 Security Baseline Assessment Using Wazuh SCA

## 1. Project Overview

This project focuses on assessing the security configuration of a Windows 11 endpoint using Wazuh Security Configuration Assessment (SCA).

The assessment uses the CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0 to identify security configuration gaps and understand recommended hardening practices.

## 2. Objectives

- Understand Windows security configuration.
- Assess endpoint security against CIS recommendations.
- Identify failed security controls.
- Investigate security misconfigurations.
- Apply appropriate remediation.
- Compare security posture before and after remediation.

## 3. Tools and Environment

| Component | Configuration |
|---|---|
| SIEM | Wazuh |
| Endpoint | Windows 11 Home |
| SIEM Server | Ubuntu Server 24.04.5 |
| Endpoint Monitoring | Wazuh Agent |
| System Monitoring | Sysmon |
| Virtualization | Oracle VirtualBox |
| Benchmark | CIS Windows 11 Enterprise v3.0.0 |

## 4. Initial Assessment Results

| Assessment | Result |
|---|---:|
| Total checks | 482 |
| Passed | 123 |
| Failed | 350 |
| Not applicable | 9 |
| Initial security score | 26% |

## 5. Findings and Investigation

Failed security controls will be investigated to understand:

- The security recommendation.
- The current system configuration.
- The potential security impact.
- Whether the control applies to Windows 11 Home.
- Appropriate remediation methods.

## 6. Remediation

Remediation activities will be documented after investigating each relevant finding.

No security setting will be changed without first understanding its purpose and potential impact.

## 7. Final Assessment

The final assessment will include:

- Updated SCA results.
- Before-and-after score comparison.
- Remediated security controls.
- Remaining configuration gaps.
- Key findings and lessons learned.

**Project Status:** In Progress
