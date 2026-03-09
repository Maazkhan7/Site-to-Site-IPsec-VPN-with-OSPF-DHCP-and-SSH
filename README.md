<div align="center">

# Site-to-Site IPsec VPN with OSPF, DHCP and SSH

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-IPSEC-2ea44f)

</div>

---

## Overview

Two branches with three VLANs each. OSPF provides the reachability, IPsec encrypts the traffic between matching VLANs, and each branch has its own server.

| Item | Detail |
|---|---|
| **Lab date** | 9 March 2026 |
| **Peers** | 1.1.1.1 and 1.1.1.2 |
| **IKE phase 1** | AES, SHA, pre-shared key, DH group 2, lifetime 86400 |
| **IPsec phase 2** | esp-aes with esp-sha-hmac, tunnel mode |
| **Branch A** | VLANs 10, 20, 30: 192.168.1.0 to 192.168.3.0 |
| **Branch B** | VLANs 40, 50, 60: 192.168.100.0 to 192.168.102.0 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
access-list 100 permit ip 192.168.1.0 0.0.0.255 192.168.100.0 0.0.0.255
access-list 100 permit ip 192.168.2.0 0.0.0.255 192.168.101.0 0.0.0.255
access-list 100 permit ip 192.168.3.0 0.0.0.255 192.168.102.0 0.0.0.255
!
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 2
 lifetime 86400
crypto isakmp key <PRE-SHARED-KEY> address 1.1.1.2
!
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
!
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 1.1.1.2
 set transform-set VPN-SET
 match address 100
!
interface Serial0/2/0
 crypto map VPN-MAP
```

## Verification

### ISAKMP SA

Phase 1 is in state QM_IDLE and ACTIVE.

![ISAKMP SA](01-isakmp-sa.png)

### IPsec SA

Phase 2: 10 packets encrypted and 16 decrypted between 192.168.1.0 and 192.168.100.0.

![IPsec SA](02-ipsec-sa.png)

### R2 route table

OSPF routes to the other branch.

![R2 route table](03-r2-route-table.png)

### DHCP server pools

DHCP pools for VLANs 40, 50 and 60.

![DHCP server pools](04-dhcp-server-pools.png)

### Ping from branch A

Ping from Branch A to Branch B.

![Ping from branch A](05-ping-from-branch-a.png)

### Ping from branch B

Ping from Branch B to Branch A and to the server.

![Ping from branch B](06-ping-from-branch-b.png)

### Web page

The web server page.

![Web page](07-web-page.png)

### SSH user1

SSH to R-2.

![SSH user1](08-ssh-user1.png)

### SSH user2

Two SSH users.

![SSH user2](09-ssh-user2.png)

> 📝 **Note:** On the diagram the crypto ACL of both routers is written in the same direction. The ACL on the second router must be the mirror image: source 192.168.100.0, destination 192.168.1.0.

## Key Takeaways

- QM_IDLE is the healthy state for IKEv1 phase 1.
- Only traffic that matches the crypto ACL is encrypted. Here VLAN 10 to VLAN 50 would travel in clear text.
- Check phase 1 first and phase 2 second. It saves time.

## Files

| File | Description |
|---|---|
| `Site-to-Site-IPsec-VPN-with-OSPF-DHCP-and-SSH.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-isakmp-sa.png` to `09-ssh-user2.png` | Verification screenshots |

*Lab completed on 9 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
