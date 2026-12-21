# Integrated Web Threat Monitoring System

**Web threat monitoring, detection, and controlled response platform**  
**Role:** Co-developer in a two-student final-year project  
**Status:** Completed academic project

## Overview and objectives

IW-TMS was developed to centralize web security telemetry, enrich suspicious activity, and support reviewable defensive actions. The system combines reverse-proxy controls, a custom web application firewall, decoy signals, Elastic Stack analytics, anomaly detection, campaign clustering, alerting, and file-integrity monitoring.

The project focused on:

- Capturing structured web request and security-event telemetry
- Combining rules, risk scoring, anomaly detection, and campaign context
- Supporting reversible response actions instead of irreversible automated blocking
- Giving an administrator a single place to review events, integrity alerts, and system status

## Architecture

![Sanitized IW-TMS architecture](../../assets/images/iw-tms-architecture.png)

Nginx receives web traffic and forwards requests through a custom FastAPI WAF. Structured JSONL events are shipped by Filebeat to Elasticsearch and reviewed in Kibana and the administration interface. Analytics components provide anomaly and campaign context, while Telegram supplies near-real-time notifications. A separate SHA-256 file-integrity workflow records and reports monitored changes.

## Main implemented features

- Custom FastAPI WAF with weighted risk scoring and decoy/honeytoken signals
- Reversible rate limiting and temporary blocking based on reviewable security events
- JSONL telemetry collection with Filebeat, Elasticsearch, Kibana, and GeoIP enrichment
- Isolation Forest anomaly detection and TF-IDF/DBSCAN campaign clustering
- Human-reviewed AI rule suggestions, reputation decay, and Telegram alerting
- SHA-256 file-integrity monitoring every five minutes with duplicate suppression and administrator visibility

## Technologies

- Python and FastAPI
- Nginx
- Filebeat, Elasticsearch, and Kibana
- Docker and Docker Compose
- AWS EC2
- Isolation Forest, TF-IDF, and DBSCAN
- Telegram Bot API

## Technical challenges and solutions

### Combining several detection signals

**Challenge:** A single web request can be weak evidence, while repeated or related events may form a meaningful campaign.

**Solution:** The project combined weighted rule output, decoy interaction, reputation, anomaly scoring, and TF-IDF/DBSCAN clustering so events could be reviewed with both request-level and campaign-level context.

### Avoiding uncontrolled automated response

**Challenge:** Aggressive automatic blocking can interrupt legitimate traffic.

**Solution:** Response actions were limited to reversible rate limits and temporary blocks, with administrator review and reputation decay allowing behavior to be reassessed over time.

### Monitoring file changes without repeated noise

**Challenge:** Frequent integrity checks can generate duplicate events for the same unchanged state.

**Solution:** The file-integrity workflow calculated SHA-256 hashes on a five-minute schedule and suppressed duplicate records before sending meaningful changes to Elastic and the administration interface.

## Verified results

- Integrated operation was validated during an approximately ten-day public AWS deployment documented in the final report.
- The final evidence shows centralized web telemetry, administration views, AI-assisted review, and file-integrity events operating together.
- No unsupported accuracy, throughput, or detection-rate metric is claimed.

## Sanitized screenshots

### Administration dashboard

![Sanitized IW-TMS administration dashboard](../../assets/images/iw-tms-admin-dashboard.png)

### AI-assisted review

![Sanitized IW-TMS AI-assisted review](../../assets/images/iw-tms-ai-review.png)

### File-integrity monitoring

![Sanitized IW-TMS file-integrity monitoring](../../assets/images/iw-tms-fim.png)

The images omit source addresses, credentials, account identifiers, private targets, and raw sensitive logs.

## Skills demonstrated

Web security monitoring, WAF engineering, structured logging, Elastic Stack operations, anomaly detection, clustering, cloud deployment, Docker, alerting, file-integrity monitoring, risk-based response, technical documentation, and team collaboration.

## Disclosure boundary

The project source code, EC2 private key, environment files, raw logs, databases, deployment configuration, and unredacted evidence are not included in this repository.
