# Nmap Network Security

A hands-on network reconnaissance and security assessment project using **Nmap** in a controlled lab environment.

The goal is to document how to discover hosts, identify exposed ports, enumerate services, and assess potential security issues — then explain what the results mean from a defensive security perspective.

> **Status:** In progress. Scan evidence and findings will be added as each lab exercise is completed.

## Objectives

- Discover active hosts on an authorized lab network
- Identify open, closed, and filtered TCP ports
- Detect services and their versions
- Perform basic OS detection where supported
- Run selected Nmap vulnerability-detection scripts against intentionally vulnerable lab targets
- Interpret findings and recommend practical defensive actions

## Lab environment

| Item | Details |
|---|---|
| Attacker machine | Kali Linux |
| Tool | Nmap 7.99 |
| Target | Localhost (`127.0.0.1`) and authorized local lab systems |
| Network | Local lab environment |

No public or third-party systems are targets for this project.

## Project structure

```text
Nmap-Network-Security/
├── README.md
├── .gitignore
├── exercises/
│   ├── 01-nmap-fundamentals.md
│   └── 02-service-enumeration.md
├── assessments/
│   └── 01-local-http-service.md
├── scans/
│   └── README.md
└── screenshots/
    ├── README.md
    └── 03-service-enumeration.png
```

## Exercises

1. [Nmap Fundamentals — Network Discovery, Port Scanning, and Service Detection](exercises/01-nmap-fundamentals.md)
2. [Service Enumeration — Identifying a Local HTTP Service](exercises/02-service-enumeration.md)

Each exercise records commands actually run, observed output, interpretation, and limitations.

## Security assessments

- [Assessment 01 — Local HTTP Test Service](assessments/01-local-http-service.md)

Assessments distinguish observed evidence from potential risks. An open port or detected service is not automatically a vulnerability.

## Main Nmap techniques

### Network discovery

Identify active hosts within an authorized lab subnet:

```bash
nmap -sn <AUTHORIZED_LAB_SUBNET>
```

### Port scanning

Check common TCP ports:

```bash
nmap <LAB_TARGET>
```

Scan all TCP ports when appropriate for the lab scope:

```bash
nmap -p- <LAB_TARGET>
```

### Service and version detection

```bash
nmap -sV -p <PORTS> <LAB_TARGET>
```

### OS detection

```bash
sudo nmap -O <LAB_TARGET>
```

OS detection is an estimate and may be inconclusive.

### Vulnerability-script assessment

Selected Nmap NSE scripts may be used against intentionally vulnerable lab targets after reviewing what each script does. Do not run broad vulnerability scripts against systems without explicit permission.

## Findings and evidence

Each completed exercise or assessment should include:

1. Objective and authorized target scope
2. Exact command used, with sensitive values sanitized
3. Relevant output or screenshot
4. Interpretation of the result
5. Defensive recommendation where appropriate
6. Limitations or uncertainties

Sanitized scan output belongs in `scans/`. Screenshots with sensitive details removed belong in `screenshots/`. Do not publish raw output containing private IPs, MAC addresses, hostnames, usernames, or other identifying details.

### Service enumeration evidence

![Nmap service/version detection result on localhost](screenshots/03-service-enumeration.png)

The screenshot shows the successful `-sV` scan of the local Python HTTP test server on TCP port 8000.

## Key concepts

- **Open:** An application is accepting connections on the scanned port.
- **Closed:** The host is reachable, but no application is listening on that port.
- **Filtered:** Nmap cannot determine whether the port is open because filtering or another network condition prevents a clear response.
- **Service detection:** Nmap probes ports to identify services and, where possible, versions.
- **OS detection:** Nmap estimates the operating system from network-stack responses; results are not guaranteed.

## Responsible use

Only scan systems you own or have explicit permission to assess. Keep testing within the agreed scope, use an isolated lab for vulnerability testing, and sanitize logs and screenshots before publishing them.

## Learning outcome

This project demonstrates practical familiarity with Nmap, network reconnaissance, service enumeration, interpreting scan output, and communicating defensive findings. Results are included only after the corresponding exercises have actually been performed.
