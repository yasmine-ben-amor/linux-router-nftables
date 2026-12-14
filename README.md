# Linux Router: VLANs, NAT and nftables Firewall

LPIC project: a router-on-a-stick in GNS3. One Linux router connects two isolated VLANs, shares an Internet connection through NAT and filters traffic with nftables.

![Topology](screenshots/01-gns3-topology.png)

## Architecture

- **Switch1:** port 0 as an 802.1Q trunk to the router, port 1 access VLAN 10 (PC1), port 2 access VLAN 20 (PC2).
- **Linux router:** a single network card split into sub-interfaces (`enp0s3.10`, `enp0s3.20`), each one the gateway of its VLAN; a WAN interface to the Internet (NAT).

## What was done

- **Inter-VLAN routing:** the 802.1Q tag is visible on the trunk; `ttl=63` proves PC1 reaches PC2 through the router.
- **NAT:** masquerade replaces PC1's private address with the router's WAN address (checked with `conntrack`).
- **nftables firewall:**

| Rule | Effect |
|------|--------|
| `policy drop` on input and forward | everything denied by default |
| `ct state established,related accept` | replies allowed |
| VLAN 10 → VLAN 20 | ICMP, HTTP and HTTPS only |
| VLAN 10 / 20 → Internet | allowed, with NAT |
| VLAN 20 → VLAN 10 | no rule, so blocked |
| SSH to the router | only from VLAN 10 (`iifname enp0s3.10 tcp dport 22 accept`) |

## Results

- PC1 reaches PC2 by ping and web (200 OK); SSH from PC1 to PC2 is blocked.
- PC2 cannot initiate connections to PC1 (isolation).
- SSH to the router works from VLAN 10 and is blocked from VLAN 20.
- Next steps: rate-limited logging of dropped packets, port forwarding (DNAT) and a DHCP server.

## Technologies

Linux, nftables, NAT, 802.1Q VLANs, conntrack, GNS3.

## Presentation

[docs/presentation.pdf](docs/presentation.pdf) (in French)

## Screenshots

**GNS3 topology**

![GNS3 topology](screenshots/01-gns3-topology.png)

**VLAN configuration on Switch1**

![VLAN configuration on Switch1](screenshots/02-vlan-configuration-on-switch1.png)

**Router configuration (802.1Q sub-interfaces)**

![Router configuration (802.1Q sub-interfaces)](screenshots/03-router-configuration-802-1q-sub-interfaces.png)
![Router configuration (802.1Q sub-interfaces)](screenshots/04-router-configuration-802-1q-sub-interfaces.png)
![Router configuration (802.1Q sub-interfaces)](screenshots/05-router-configuration-802-1q-sub-interfaces.png)

**PC1 configuration (VLAN 10)**

![PC1 configuration (VLAN 10)](screenshots/06-pc1-configuration-vlan-10.png)
![PC1 configuration (VLAN 10)](screenshots/07-pc1-configuration-vlan-10.png)

**PC2 configuration (VLAN 20)**

![PC2 configuration (VLAN 20)](screenshots/08-pc2-configuration-vlan-20.png)
![PC2 configuration (VLAN 20)](screenshots/09-pc2-configuration-vlan-20.png)
![PC2 configuration (VLAN 20)](screenshots/10-pc2-configuration-vlan-20.png)
![PC2 configuration (VLAN 20)](screenshots/11-pc2-configuration-vlan-20.png)

**NAT (masquerade)**

![NAT (masquerade)](screenshots/12-nat-masquerade.png)
![NAT (masquerade)](screenshots/13-nat-masquerade.png)
![NAT (masquerade)](screenshots/14-nat-masquerade.png)

**Final nftables firewall**

![Final nftables firewall](screenshots/15-final-nftables-firewall.png)
![Final nftables firewall](screenshots/16-final-nftables-firewall.png)

**Test: PC1 to PC2 ping (allowed)**

![Test: PC1 to PC2 ping (allowed)](screenshots/17-test-pc1-to-pc2-ping-allowed.png)

**Test: PC1 to PC2 web (allowed, 200 OK)**

![Test: PC1 to PC2 web (allowed, 200 OK)](screenshots/18-test-pc1-to-pc2-web-allowed-200-ok.png)

**Test: PC1 to PC2 SSH (blocked)**

![Test: PC1 to PC2 SSH (blocked)](screenshots/19-test-pc1-to-pc2-ssh-blocked.png)

**Test: SSH to the router from VLAN 10 (allowed)**

![Test: SSH to the router from VLAN 10 (allowed)](screenshots/20-test-ssh-to-the-router-from-vlan-10-allowed.png)

**Test: PC1 to the Internet (ICMP)**

![Test: PC1 to the Internet (ICMP)](screenshots/21-test-pc1-to-the-internet-icmp.png)

**Test: PC1 to the Internet through NAT**

![Test: PC1 to the Internet through NAT](screenshots/22-test-pc1-to-the-internet-through-nat.png)

**Test: PC2 to PC1 (isolation, blocked)**

![Test: PC2 to PC1 (isolation, blocked)](screenshots/23-test-pc2-to-pc1-isolation-blocked.png)

**Test: SSH to the router from VLAN 20 (blocked)**

![Test: SSH to the router from VLAN 20 (blocked)](screenshots/24-test-ssh-to-the-router-from-vlan-20-blocked.png)

**Test: PC2 to the Internet (ICMP)**

![Test: PC2 to the Internet (ICMP)](screenshots/25-test-pc2-to-the-internet-icmp.png)

**Active rules**

![Active rules](screenshots/26-active-rules.png)

**Blocking logs**

![Blocking logs](screenshots/27-blocking-logs.png)
![Blocking logs](screenshots/28-blocking-logs.png)

**NAT tracking with conntrack**

![NAT tracking with conntrack](screenshots/29-nat-tracking-with-conntrack.png)

**802.1Q tags on the trunk**

![802.1Q tags on the trunk](screenshots/30-802-1q-tags-on-the-trunk.png)


---
**Author:** Yasmine Ben Amor, Network and Systems Engineering student, ISIMA Mahdia (2026)
