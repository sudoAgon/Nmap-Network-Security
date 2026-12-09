# Exercise 02 — Service Enumeration

## Objective

Use Nmap service/version detection to identify the application listening on a known TCP port in a controlled local lab.

## Lab setup

- Operating system: Kali Linux
- Tool: Nmap 7.99
- Target: `127.0.0.1` (loopback interface)
- Test service: Python's built-in HTTP server
- Listening port: `8000/tcp`

The HTTP server was started locally with:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Binding the server to `127.0.0.1` restricted it to the local machine.

## Scan performed

Command:

```bash
nmap -sV -p 8000 127.0.0.1
```

- `-sV`: enables service/version detection by sending additional probes to identify services.
- `-p 8000`: scans only TCP port 8000.
- `127.0.0.1`: targets the local loopback interface.

## Observed result

Actual Nmap output:

```text
PORT     STATE SERVICE VERSION
8000/tcp open  http    SimpleHTTPServer 0.6 (Python 3.14.7)
```

### Screenshot evidence

![Nmap service/version detection result on localhost](../screenshots/03-service-enumeration.png)

## Interpretation

| Field | Observation | Meaning |
|---|---|---|
| Port | `8000/tcp` | The scan examined TCP port 8000. |
| State | `open` | A service was accepting connections on that port. |
| Service | `http` | Nmap identified the service as HTTP. |
| Version | `SimpleHTTPServer 0.6 (Python 3.14.7)` | Nmap's service detection identified the Python HTTP server fingerprint and reported the Python version. |

This demonstrates the difference between basic port scanning and service enumeration. A basic scan can report that a port is open; adding `-sV` attempts to identify the software responding on that port.

## Security considerations

- An open port is not automatically a vulnerability. It indicates that a service is reachable from the scanning context.
- Exposed services should be intentional, necessary, maintained, and appropriately restricted.
- This test server was bound to the loopback address and was stopped after the scan.
- Service/version detection is based on network responses and fingerprints. It is useful evidence, but it is not absolute proof of the exact software configuration.
- This scan covered one TCP port on the local machine. It did not test for vulnerabilities or assess other hosts.

## Key takeaways

1. `-sV` adds service/version identification to a port scan.
2. Nmap can identify the application protocol and provide a software fingerprint.
3. Findings must be interpreted in context; an open port alone does not establish risk.
4. Testing a service on loopback provides a controlled way to learn enumeration without probing other devices.

## Status

Completed. The result above was observed in the local lab on 2026-12-09.
