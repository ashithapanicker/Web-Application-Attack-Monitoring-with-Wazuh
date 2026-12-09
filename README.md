# Web Application Attack Monitoring with Wazuh

## Project Overview

This project focuses on monitoring web application activity and detecting suspicious requests using Wazuh SIEM.

The lab uses Kali Linux to generate controlled test traffic against an OWASP Juice Shop web application hosted behind an Nginx reverse proxy. Logs are collected by the Wazuh Agent and analyzed by the Wazuh Manager using custom detection rules.

The objective is to understand how a SOC analyst can monitor web traffic, identify suspicious patterns, investigate security alerts, and document findings.

## Lab Architecture

```text
Kali Linux
    |
    | Controlled Test Traffic
    v
Nginx Reverse Proxy
    |
    v
OWASP Juice Shop (Docker)
    |
    | Web / Application / Linux Logs
    v
Wazuh Agent
    |
    v
Wazuh Manager
    |
    v
Wazuh Indexer
    |
    v
Wazuh Dashboard
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Kali Linux | Controlled security testing |
| Ubuntu Server | Web server and agent environment |
| OWASP Juice Shop | Vulnerable web application |
| Docker | Application containerization |
| Nginx | Reverse proxy and access logging |
| Wazuh Agent | Log collection |
| Wazuh Manager | Security event analysis and detection |
| Wazuh Indexer | Alert storage and searching |
| Wazuh Dashboard | Security monitoring and visualization |

## Key Project Components

### 1. Web Log Collection
Configured Wazuh log monitoring for:
- Nginx access logs
- Nginx error logs
- Linux authentication logs
- Docker container logs

### 2. Custom Detection Rules

Developed starter detection rules for identifying suspicious web request patterns.

| Rule ID | Detection |
|---|---|
| 100100 | Directory traversal indicator |
| 100101 | SQL injection keyword indicator |
| 100102 | SQL logic indicator |
| 100103 | Script-related / XSS indicator |
| 100104 | Scanner user-agent indicator |
| 100105 | HTTP 500 error indicator |

These are keyword-based detection rules and identify suspicious indicators, not confirmed successful attacks.

### 3. Controlled Security Testing

The lab workflow includes testing with:
- Normal HTTP requests
- Suspicious URL patterns
- SQL injection-related keywords
- Script-related request parameters
- Repeated HTTP 404 requests

### 4. Security Monitoring

Wazuh Dashboard is used in the monitoring workflow to review:
- Security alerts
- Detection rule IDs
- Alert severity
- Source IP addresses
- Event timestamps
- Suspicious request patterns

### 5. Incident Investigation

The investigation workflow focuses on:

1. Validating the security alert.
2. Identifying the source IP and affected endpoint.
3. Reviewing related web requests and timestamps.
4. Checking application responses and authentication activity.
5. Assessing potential impact.
6. Documenting findings and recommended actions.

### 6. Automated Reporting

The project guide also covers a Python-based reporting workflow designed to generate:

- CSV alert summaries
- HTML security reports
- Top detection rules
- Top source IP addresses
- High-severity alert summaries

A cron-based daily reporting schedule is included in the lab design.

## Learning Outcomes

- Understanding SIEM-based web application monitoring.
- Understanding centralized log collection.
- Creating custom Wazuh detection rules.
- Identifying suspicious web request patterns.
- Understanding alert severity and false positives.
- Following a basic SOC alert investigation workflow.
- Understanding automated security reporting.

## Repository Documentation Note

This repository documents the project architecture, lab workflow, detection logic, and technical approach using the retained project guide.

Original screenshots, exported alerts, and other implementation evidence were not retained. Therefore, this repository does not present fabricated screenshots, logs, or test results as proof of execution.

The detection examples and reporting workflow are documented as lab configurations and procedures rather than independently verified historical results.

## Lab Safety

- Testing is intended for an isolated lab environment.
- OWASP Juice Shop should not be exposed to the public internet.
- Security testing should only be performed against systems you own or have permission to test.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Wazuh Custom Rules](https://documentation.wazuh.com/current/user-manual/ruleset/rules/custom.html)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)

---

**Project:** Web Application Attack Monitoring with Wazuh  
**Domain:** Cybersecurity | SOC | SIEM | Blue Team
