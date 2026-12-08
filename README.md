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

Record the actual environment used before adding scan results:

| Item | Details |
|---|---|
| Attacker machine | Kali Linux |
| Tool | Nmap |
| Nmap version | To be recorded |
| Target | Localhost or an isolated lab VM that I own or have permission to test |
| Network | To be recorded |

No public or third-party systems are targets for this project.

## Project structure

```text
Nmap-Network-Security/
├── README.md
├── .gitignore
├── exercises/
│   └── 01-nmap-fundamentals.md
├── scans/
│   └── README.md
└── screenshots/
    └── README.md
```

## Exercises

Completed practical notes: [Nmap Fundamentals — Network Discovery, Port Scanning, and Service Detection](exercises/01-nmap-fundamentals.md). This write-up uses sanitized findings from scans actually performed.

### 1. Network discovery

**Purpose:** Identify which hosts are online in an authorized lab subnet.

Example command (replace the example subnet with your own lab subnet):

```bash
nmap -sn 192.168.1.0/24
```

Record the subnet tested, discovered hosts, and how the results were verified. Do not publish public IP addresses or other sensitive network details.

### 2. Port scanning

**Purpose:** Determine which TCP ports are open on a lab target.

```bash
nmap -p- <LAB_TARGET>
```

For a faster initial check of common ports:

```bash
nmap <LAB_TARGET>
```

### 3. Service and version detection

**Purpose:** Identify services listening on discovered open ports.

```bash
nmap -sV -p <PORTS> <LAB_TARGET>
```

Document the detected service, version (if available), and why unnecessary exposed services can increase attack surface.

### 4. OS detection

**Purpose:** Attempt to identify the target operating system.

```bash
sudo nmap -O <LAB_TARGET>
```

OS detection is an estimate and may be inconclusive, especially when the target filters probes or is behind network address translation.

### 5. Vulnerability-script assessment

**Purpose:** Use selected Nmap NSE vulnerability scripts against an intentionally vulnerable lab machine that I own or am authorized to test.

Start by reviewing the specific script and its effects. Do not run broad vulnerability scripts against systems without explicit permission. Record the target, script name, output, limitations, and recommended remediation.

## Findings and evidence

Each completed exercise should include:

1. Objective and authorized target scope
2. Exact command used (with sensitive values sanitized)
3. Relevant output or screenshot
4. Interpretation of the result
5. Defensive recommendation
6. Limitations or uncertainties

Scan output files belong in `scans/`. Screenshots with sensitive details removed belong in `screenshots/`.

## Key concepts

- **Open:** An application is accepting connections on the scanned port.
- **Closed:** The host is reachable, but no application is listening on that port.
- **Filtered:** Nmap cannot determine whether the port is open because packet filtering or another network condition prevents a clear response.
- **Service detection:** Nmap probes open ports to identify the service and, where possible, its version.
- **OS detection:** Nmap estimates the operating system from network-stack responses; results are not guaranteed.

## Responsible use

Only scan systems you own or have explicit permission to assess. Keep testing within the agreed scope, use an isolated lab for vulnerability testing, and sanitize logs and screenshots before publishing them.

## Learning outcome

This project is intended to demonstrate practical familiarity with Nmap, network reconnaissance, service enumeration, interpreting scan output, and communicating defensive findings. Results will be added only after the corresponding exercises have actually been performed.
