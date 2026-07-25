# 01 — Recon: Host Discovery

## Overview

The first phase of the assessment identifies which hosts are live on the
target subnet before deeper enumeration begins. This was done with an
`nmap` ping sweep against the full `/24` range.

## Objectives

- Identify all live hosts on the `192.168.237.0/24` lab subnet.
- Record MAC addresses to distinguish virtual machines on the network.
- Select the target host for further enumeration.

## Important Terminology

| Term | Definition |
|---|---|
| Host discovery | Determining which IP addresses on a network have an active, reachable system |
| Ping sweep | Sending ICMP/ARP probes across a range of addresses to detect live hosts without port scanning |
| ICMP Echo | A network-layer request/reply used to test host reachability |

## Concepts Explained

A ping sweep (`-sn`) tells `nmap` to skip port scanning and only determine
whether each host in the target range responds. This builds an initial
map of a network quickly, before spending time on full service
enumeration of every address.

## Commands and Syntax

```bash
sudo nmap -sn -PE 192.168.237.0/24
```

## Command Breakdown

| Flag | Description |
|---|---|
| `-sn` | Ping scan only — disables port scanning |
| `-PE` | Use ICMP Echo Request for host discovery |
| `192.168.237.0/24` | Target range — the full lab subnet |

## Examples

**Command:**

```bash
sudo nmap -sn -PE 192.168.237.0/24
```

**Result:**

```text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-07-24 23:07 +0300
Nmap scan report for 192.168.237.1
Host is up (0.00042s latency).
MAC Address: 00:50:56:C0:00:08 (VMware)
Nmap scan report for 192.168.237.2
Host is up (0.00024s latency).
MAC Address: 00:50:56:F1:54:6F (VMware)
Nmap scan report for 192.168.237.142
Host is up (0.00023s latency).
MAC Address: 00:0C:29:77:D9:70 (VMware)
Nmap scan report for 192.168.237.254
Host is up (0.00020s latency).
MAC Address: 00:50:56:E1:7F:B5 (VMware)
Nmap scan report for 192.168.237.130
Host is up.
Nmap done: 256 IP addresses (5 hosts up) scanned in 4.46 seconds
```

## Screenshots

![Nmap ping sweep results showing five live hosts](../../images/nmap-host-discovery.png)

## Observations

- Five hosts responded on the subnet. Every MAC vendor resolves to
  VMware, confirming this is a fully virtualized lab network.
- `192.168.237.1`, `.2`, and `.254` are consistent with virtual networking
  infrastructure (gateway/host-only adapters) rather than assessment
  targets.
- `192.168.237.130` is the attacker machine — no MAC address is returned
  since it is the scanning host itself.
- `192.168.237.142` was selected as the assessment target for the next
  phase (see [02 — Enumeration](../02-Enumeration/README.md)).

## Common Mistakes

- Skipping host discovery and scanning the entire `/24` range with a full
  port scan, which is significantly slower than a targeted scan against a
  confirmed live host.
- Forgetting `sudo`/root privileges, which are required for raw ICMP/ARP
  probes in `nmap`.

## Notes

A `sudo` password prompt appears in the terminal output, but the value
itself is not captured, consistent with standard local `sudo`
authentication.

## Additional Context

> [!NOTE]
> Supplementary background, not derived from the lab notes.

By default (without `-sn`), `nmap` combines host discovery and port
scanning into a single run. Separating host discovery into its own pass
is a common methodology choice for larger ranges, since it avoids wasting
time port-scanning addresses that never respond.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)

## Key Takeaways

- A ping sweep is an efficient first step to scope a target range down to
  live hosts before deeper enumeration.
- MAC address vendor prefixes are a quick way to confirm you are working
  inside a virtualized lab environment.
