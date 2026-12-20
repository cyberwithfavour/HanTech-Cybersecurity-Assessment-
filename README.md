# HanTech Cybersecurity Capstone

### From Vulnerability to Compliance: Securing Legacy and Cloud Systems at HanTech

**Programme:** TS Academy – Cybersecurity  
**Group:** 99  
**Project Type:** Group Capstone Project  
**Assessment Date:** 5 November 2026

## Project Overview

This project involved a cybersecurity assessment of a Metasploitable 2 training environment using OpenVAS.

The objective was to identify security vulnerabilities, examine their potential risks to an organisation, and recommend appropriate technical controls and governance practices.

The project also explored how cloud security principles, including Identity and Access Management (IAM), Multi-Factor Authentication (MFA), least privilege and the shared responsibility model, can support organisational security.

## Tools and Environment

- **OpenVAS:** Vulnerability scanning and assessment.
- **Metasploitable 2:** Intentionally vulnerable lab environment used as the scan target.

## Assessment Summary

The supplied OpenVAS scan report recorded:

| Scan Metric | Result |
|---|---:|
| Total displayed findings | 29 |
| Critical | 5 |
| High | 7 |
| Medium | 16 |
| Low | 1 |
| Highest reported CVSS | 10.0 |
| QoD threshold | 70% |

Five findings were selected for detailed review:

1. Distributed Ruby (dRuby/DRb) remote command execution.
2. Passwordless root access through rlogin.
3. Backdoored vsftpd 2.3.4 package.
4. Legacy TWiki security vulnerabilities.
5. PHP CGI argument injection.

## My Contributions

As the group leader, my contributions included:

- Coordinating group members and project activities.
- Performing OpenVAS vulnerability scanning and identifying security findings.
- Contributing to the technical assessment and interpretation of scan results.
- Participating in the preparation and organisation of the final assessment report.

## Group Project Deliverables

The group assessment covered:

- Vulnerability identification and analysis.
- Risk assessment and prioritisation.
- Recommended technical security controls.
- Governance, Risk and Compliance (GRC) policy recommendations.
- Cloud security principles and recommendations.
- Final cybersecurity assessment report.

## Assessment Limitations

The assessment was based on the supplied OpenVAS scan results from the Metasploitable 2 training environment.

The reported vulnerabilities were not independently validated through exploitation, and remediation was not tested as part of the assessment.

The scan did not assess an actual HanTech cloud environment. Cloud security recommendations were based on the principles covered in the project.

## Project Report

The full group assessment report is available in the `report` folder.

## Skills Demonstrated

- Vulnerability Assessment
- OpenVAS
- Security Risk Assessment
- Vulnerability Prioritisation
- Security Controls
- Governance, Risk and Compliance
- Cloud Security Fundamentals
- Team Coordination and Technical Reporting

---

**Project completed as part of the TS Academy Cybersecurity Programme, Group 99.**