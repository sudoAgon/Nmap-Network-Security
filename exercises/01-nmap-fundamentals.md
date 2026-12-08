# Nmap Fundamentals: Network Discovery, Port Scanning, and Service Detection

## Lab scope

These exercises were performed from Kali Linux using Nmap 7.99 on a private local network. The exact private IP addresses, MAC addresses, and device identifiers are intentionally omitted from this public write-up.

Only scan systems you own or have explicit permission to assess.

## 1. Network discovery

**Objective:** Find which hosts respond on the local subnet without performing a port scan.

**Command used:**

```bash
sudo nmap -sn <AUTHORIZED_LOCAL_SUBNET>/24
```

**What the command does:**

- `nmap` starts the scanner.
- `-sn` performs host discovery and skips the port scan.
- The subnet specifies the range of addresses to check.

**Observed result:**

- Nmap reported four hosts as up.
- One responding host was the Kali machine running the scan.
- Three additional hosts responded on the local network.
- Nmap displayed MAC-vendor information for the other hosts. Vendor identification is only a clue and does not reliably identify the exact device.

**Interpretation:** Host discovery answers which devices appear reachable at the time of the scan. It does not tell us which applications or services are available on those devices.

## 2. Port scanning

**Objective:** Check common TCP ports on the Kali machine.

**Command used:**

```bash
sudo nmap <KALI_LAB_IP>
```

When run with elevated privileges, Nmap used a TCP SYN scan. By default, this command checks the 1,000 most common TCP ports.

**Observed result:**

- The host was up.
- Nmap scanned 1,000 TCP ports.
- All 1,000 ports were reported as filtered (no response).
- Nmap did not identify any open ports in this scan.

**Interpretation:** A filtered result means Nmap could not determine whether a port was open or closed because it did not receive a response that resolved the state. A firewall or packet-filtering rule may silently drop probes.

**Important limitation:** This result does not prove that all ports are closed. It describes what Nmap could determine from this scan and this network configuration.

## 3. Service and version detection

**Objective:** Learn what software may be listening on open ports.

**Command used:**

```bash
sudo nmap -sV <AUTHORIZED_TARGET_IP>
```

**What `-sV` does:**

Nmap probes detected open ports to identify the service and, where possible, its software version. It is service/version detection, not host discovery.

**Observed result on one responding lab-network device:**

| Port | State | Nmap service identification |
|---|---|---|
| 2869/tcp | Open | HTTP — Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP) |
| 5357/tcp | Open | HTTP — Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP) |

Nmap also reported Windows-related service information.

**Interpretation:**

- An open port indicates that a service is accepting connections.
- The service fingerprint suggested Microsoft HTTPAPI and a Windows environment.
- Ports 2869 and 5357 can be associated with Windows device-discovery and device-communication functionality.
- Service fingerprints are clues, not absolute proof of the exact operating system or device identity.

A second target supplied to the same command did not appear as up in that scan. This only means it did not respond to that scan; it does not prove the device was powered off.

## 4. Understanding TCP port states

| State | Meaning |
|---|---|
| **Open** | An application is listening and accepting connections on the port. |
| **Closed** | The host responded, but no application is listening on that port. |
| **Filtered** | Nmap cannot determine whether the port is open or closed because packet filtering or another network condition prevents a clear response. |

An open port is not automatically a vulnerability. It is an exposed service that should be understood and assessed in context.

## 5. Commands learned

| Command | Purpose |
|---|---|
| `nmap -sn <SUBNET>` | Discover hosts without a port scan |
| `nmap <TARGET>` | Scan the 1,000 most common TCP ports by default |
| `nmap -sV <TARGET>` | Detect services and their versions on open ports |

## 6. Key takeaways

- Host discovery and port scanning answer different questions.
- Service/version detection helps explain what may be running behind an open port.
- Open, closed, and filtered are different port states and should not be treated as interchangeable.
- A scan result is evidence from a particular moment and network path; it should not be overstated.
- MAC-vendor and service-fingerprint results can help with investigation, but they do not conclusively identify a device.

## Evidence and privacy

The findings above are based on scans actually performed during this lab. Exact private IP addresses, MAC addresses, and device identifiers have been omitted. Raw scan output and screenshots should be sanitized before being committed to the repository.
