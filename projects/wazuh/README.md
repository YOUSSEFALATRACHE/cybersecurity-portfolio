# Wazuh Security Monitoring

**Centralized host monitoring and file-integrity lab**  
**Role:** Student deployer and analyst  
**Status:** Completed academic lab

## Overview and objectives

This lab deployed Wazuh to collect and review security telemetry from Linux hosts. The objective was to centralize host events, apply custom detection logic, monitor file changes, and investigate alerts through dashboards.

## Architecture

```mermaid
flowchart LR
    A1[Linux Agent] --> M[Wazuh Manager]
    A2[Linux Agent] --> M
    M --> R[Rules and Alert Processing]
    R --> O[OpenSearch]
    O --> D[Security Dashboards]
    F[File-Integrity Monitoring] --> M
```

The public diagram omits hostnames, addresses, credentials, agent keys, and deployment-specific configuration.

## Main implemented features

- Wazuh manager and Linux agent deployment
- Centralized host security logs and alert processing
- Custom detection rules for selected monitored events
- File-integrity monitoring for tracked changes
- OpenSearch-backed dashboards for alert review

## Technologies

- Wazuh
- Linux
- OpenSearch
- Host logging and file-integrity monitoring

## Technical challenge and solution

**Challenge:** Host events are distributed across endpoints and can be difficult to review consistently.

**Solution:** Wazuh agents forwarded Linux telemetry to a central manager, where custom rules and file-integrity monitoring produced reviewable alerts. OpenSearch dashboards provided a central view for investigation.

## Verified results

- Manager-to-agent telemetry collection was established in the lab.
- Custom detection rules, file-integrity monitoring, and dashboard-based alert review were implemented.
- No unsupported event volume, detection-rate, or response-time metric is claimed.

## Screenshot availability

No sanitized screenshot from the original lab was available for safe publication. The architecture diagram above documents the verified workflow without fabricating dashboard evidence.

## Skills demonstrated

Host-based monitoring, centralized logging, detection-rule development, file-integrity monitoring, Linux administration, dashboard investigation, and troubleshooting.

## Disclosure boundary

Agent keys, configuration files, host identifiers, raw logs, database contents, and private deployment details are not included in this repository.
