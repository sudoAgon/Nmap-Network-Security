# Security Assessment 01 — Local HTTP Test Service

## Assessment summary

| Item | Details |
|---|---|
| Assessment type | Local service exposure review |
| Target | `127.0.0.1` (loopback) |
| Port | `8000/tcp` |
| Detected service | `http` |
| Service fingerprint | `SimpleHTTPServer 0.6 (Python 3.14.7)` |
| Detection method | Nmap service/version detection (`-sV`) |
| Assessment date | 2026-12-09 |
| Scope | One TCP port on the local machine |

This assessment is based only on the controlled localhost experiment documented in [Exercise 02 — Service Enumeration](../exercises/02-service-enumeration.md).

## Finding 01 — Temporary HTTP service listening on localhost

### Evidence

The test server was started with:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Nmap command:

```bash
nmap -sV -p 8000 127.0.0.1
```

Observed output:

```text
PORT     STATE SERVICE VERSION
8000/tcp open  http    SimpleHTTPServer 0.6 (Python 3.14.7)
```

The server was stopped after the scan.

### Analysis

Nmap identified an HTTP service listening on TCP port 8000. Because the server was explicitly bound to `127.0.0.1`, it was configured to accept connections through the local loopback interface rather than the machine's network interfaces.

Python's built-in HTTP server is intended for simple testing, not production hosting. It serves files from its current working directory and does not provide production-grade access controls. If such a server were exposed to an untrusted network, files in the served directory could be accessible to clients able to connect.

The experiment did not test access from another machine, inspect the served directory, or identify any exploitable vulnerability.

### Risk assessment

**Observed risk in this lab: Low / informational.**

The service was temporary, bound to loopback, and stopped after testing. The scan provides no evidence that it was reachable from other devices.

**Potential risk if misconfigured:** If a developer starts the same server on a network-facing interface or otherwise exposes it beyond localhost, unintended file disclosure may occur depending on the working directory and network access controls.

This is a configuration consideration, not a confirmed vulnerability in the tested setup.

### Recommendations

1. Use Python's built-in HTTP server only for temporary development and testing.
2. Keep test servers bound to `127.0.0.1` when remote access is not required.
3. Avoid running temporary servers from directories containing sensitive files.
4. Stop temporary services when testing is complete.
5. Use a properly configured production web server and appropriate access controls when hosting content for others.

### Limitations

- Only TCP port 8000 on `127.0.0.1` was scanned.
- Service/version identification is based on Nmap's network probes and fingerprint database.
- No vulnerability scripts, authentication tests, directory review, or remote-host connectivity tests were performed.
- This assessment does not establish whether any other service or host is secure.

## Conclusion

The lab demonstrated how Nmap service/version detection can identify an HTTP service and provide a software fingerprint. It also reinforced that an open port is not automatically a vulnerability: exposure, configuration, access controls, and context determine the security significance of a service.

No exploitable vulnerability was identified or claimed in this exercise.
