# ScopeHarbor

**Authorization-first external attack-surface monitoring platform**  
**Role:** Designer and developer  
**Status:** Completed personal project

## Overview and objectives

ScopeHarbor helps an analyst maintain an evidence-based view of an organization's approved internet-facing assets. It combines passive intelligence with bounded active checks, then turns collected evidence into reviewable candidates, correlated findings, and asset changes.

The project was designed to solve four practical problems:

- Discovering externally visible assets without losing control of the authorized scope
- Separating raw observations from verified, analyst-ready security findings
- Repeating checks on a schedule and tracking changes over time
- Presenting evidence, system health, and finding status in one analyst workflow

## Architecture

![Sanitized ScopeHarbor architecture](../../assets/images/scopeharbor-architecture.png)

The platform uses a Next.js and React application layer with Cloudflare D1 and Drizzle ORM for durable state. A scheduler creates monitored work, while containerized workers run bounded collection and verification tasks. Scope Guard checks authorization and hostname boundaries before execution and again before results are accepted. The pipeline normalizes observations, promotes verified candidates, correlates related evidence, and manages the finding lifecycle shown in the dashboards.

## Main implemented features

- Authorization records and strict FQDN/subdomain boundaries enforced before collection and result acceptance
- Scheduled monitoring for certificate transparency, DNS and mail posture, HTTP/TLS hygiene, sensitive endpoints, technology lifecycle, takeover indicators, public secret candidates, lookalike domains, cloud mappings, and asset drift
- Passive discovery combined with bounded Katana crawling and ffuf content discovery in hardened Docker workers
- Normalized observations, verification queues, analyst-approved asset promotion, evidence minimization, correlation, and finding lifecycle controls
- Duplicate-execution leases, checkpoints, durable spooling, worker heartbeat, provider health, retry handling, and analyst dashboards

## Technologies and integrations

- TypeScript, Next.js, React, Node.js
- Cloudflare D1 and Drizzle ORM
- Docker and Docker Compose
- Katana and ffuf
- Cert Spotter, Cloudflare DNS over HTTPS, GitHub Code Search, Common Crawl, and endoflife.date

## Technical challenges and solutions

### Controlling scope across asynchronous workers

**Challenge:** Scheduled and worker-based collection can continue after authorization or scope data changes.

**Solution:** ScopeHarbor validates authorization and hostname boundaries before execution and revalidates returned results before they enter the evidence pipeline. Duplicate-execution leases and analyst approval further reduce uncontrolled or duplicate changes.

### Turning noisy discovery into useful findings

**Challenge:** External discovery produces repeated, incomplete, and low-confidence observations.

**Solution:** The system separates observations, candidates, assets, and findings; applies verification before promotion; correlates related evidence; and tracks lifecycle state so analysts can distinguish new, recurring, resolved, and reopened issues.

### Making scheduled collection recoverable

**Challenge:** Network tools and external providers can fail or time out independently.

**Solution:** Workers use checkpoints, durable result spooling, heartbeat reporting, retry controls, and provider-health visibility so partial failures remain reviewable and recoverable.

## Verified results

- Production build completed successfully with the project's required Node.js runtime.
- Automated test suite completed with **72 of 72 tests passing** and no failures.
- Final implementation and documentation were reviewed before preparing this public summary.

## Sanitized visual evidence

![ScopeHarbor project cover](../../assets/images/scopeharbor-cover.png)

The public repository includes the reviewed project cover and architecture diagram. No application screenshot was added because a sanitized final-interface capture was not available; the documentation does not substitute a fabricated interface for project evidence. Credentials, private targets, raw findings, and deployment details remain excluded.

## Skills demonstrated

Security architecture, attack-surface discovery, authorization and scope enforcement, evidence normalization, verification workflows, scheduled systems, worker reliability, API integration, TypeScript development, database design, Docker operations, automated testing, and security-focused product design.

## Disclosure boundary

The application source code, private Git history, worker credentials, environment files, database contents, raw findings, and deployment configuration are not included in this repository.
