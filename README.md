# Rocky Linux Kea DHCP Server with MikroTik DHCP Relay (GNS3)

This lab started as a simple "can I get Kea DHCP working with a MikroTik relay?" project and slowly grew into a small multi-site network with VLANs, routing, centralized DNS, and NTP.

The goal was to understand how DHCP relays actually work across routed networks instead of simply following a guide. Along the way I broke plenty of things, learned how to troubleshoot them, and ended up with a much better understanding of MikroTik, Kea DHCP, GNS3, and Rocky Linux networking.

**Current Status:** Stage 4 complete ✅  
(Multi-VLAN DHCP relay, branch site, Unbound DNS, and internet access.)

---

## What This Lab Does

- Centralized DHCP using Kea DHCP on Rocky Linux
- DHCP relays using MikroTik CHR routers
- Multiple VLANs served from a single DHCP server
- A branch site connected over a routed link
- Centralized DNS using Unbound
- Centralized NTP using Chrony
- Built entirely inside GNS3
- Tested and troubleshooted with packet captures and logs

---

## Topology

![Topology Diagram](https://github.com/user-attachments/assets/b45e7851-c189-42c2-8997-388bbee51250)

---

## IP Plan

| Network | Subnet | Gateway | Notes |
|----------|----------|----------|----------|
| Services (Kea VM) | 10.0.99.0/24 | 10.0.99.1 (r1 ether1) | Kea server is 10.0.99.10 |
| Users | 10.0.10.0/24 | 10.0.10.1 (r1 VLAN10) | DHCP pool 10.0.10.100-10.0.10.200 |
| Staff | 10.0.20.0/24 | 10.0.20.1 (r1 VLAN20) | DHCP pool 10.0.20.100-10.0.20.200 |
| Guests | 10.0.30.0/24 | 10.0.30.1 (r2 VLAN30) | DHCP pool 10.0.30.100-10.0.30.200 |

Addresses `.2` through `.99` are intentionally left available for static devices such as servers, printers, access points, or future lab additions.

---

## How the DHCP Relay Works

This was one of the main things I wanted to understand during the project.

A DHCP client starts by sending a broadcast packet, but routers don't forward broadcasts between networks. Without some help, a DHCP server sitting on another subnet would never see the request.

That's where the relay comes in:

1. A client broadcasts a DHCP Discover.
2. The router receives the broadcast on the client VLAN.
3. The router forwards it as a unicast packet to the Kea server.
4. The router inserts its own interface address (`giaddr`) into the request.
5. Kea uses that relay address to determine which subnet the client belongs to.
6. Kea responds to the relay.
7. The relay forwards the response back to the client.

For this to work correctly, Kea needs:

- A matching `subnet4` definition
- A valid route back to the relay
- The relay address to fall within the configured subnet

---

## Components

| Component | Role | Version |
|------------|------------|------------|
| Rocky Linux | DHCP, DNS, and NTP server | 10.3 |
| MikroTik CHR | Routing and DHCP relay | RouterOS CHR |
| GNS3 | Network simulation platform | Current |
| VPCS | Test clients | Built into GNS3 |
| VMware Workstation | Rocky Linux VM | Current |

---

# Setup

## 1. Configure the Rocky Linux VM

I configured a static address using `nmtui`.

```text
IP Address: 10.0.99.10
Gateway:   10.0.99.1
```

This machine eventually became the DHCP, DNS, and NTP server for the entire lab.

---

## 2. Install Kea DHCP

```bash
sudo dnf install kea -y

sudo firewall-cmd --permanent --add-service=dhcp
sudo firewall-cmd --reload
```

---

## 3. Configure Kea

File location:

```text
/etc/kea/kea-dhcp4.conf
```

(A copy is also included in `configs/`.)

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "ens36" ],
      "dhcp-socket-type": "udp"
    },

    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/var/run/kea/kea4-ctrl-socket"
    },

    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },

    "valid-lifetime": 3600,

    "option-data": [
      { "name": "domain-name-servers", "data": "10.0.99.10" },
      { "name": "domain-name", "data": "lan.com" }
    ],

    "subnet4": [
      {
        "id": 10,
        "subnet": "10.0.10.0/24",
        "pools": [
          { "pool": "10.0.10.100 - 10.0.10.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "10.0.10.1" }
        ]
      },
      {
        "id": 20,
        "subnet": "10.0.20.0/24",
        "pools": [
          { "pool": "10.0.20.100 - 10.0.20.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "10.0.20.1" }
        ]
      },
      {
        "id": 30,
        "subnet": "10.0.30.0/24",
        "pools": [
          { "pool": "10.0.30.100 - 10.0.30.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "10.0.30.1" }
        ]
      }
    ]
  }
}
```

### Notes

- `dhcp-socket-type: udp` is used because every DHCP request reaches Kea through a relay.
- The lab domain is `lan.com`.
- The DHCP server also advertises itself as the DNS server.
- DNS is provided by Unbound running on the same Rocky Linux VM.

Validate the configuration before restarting the service:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

One of the coolest parts of the project was watching the DHCP DORA process (Discover, Offer, Request, Acknowledge) happen live while testing clients.

![DHCP DORA Process](https://github.com/user-attachments/assets/34ccddc7-5c1b-436f-81fa-96747c44c387)

---

## 4. Configure Router 1

```routeros
/interface vlan
add comment=users interface=ether2 name=vlan10 vlan-id=10
add comment=staff interface=ether2 name=vlan20 vlan-id=20

/ip address
add address=10.0.99.1/24 comment=KeaRelay interface=ether1 network=10.0.99.0
add address=10.0.10.1/24 interface=vlan10 network=10.0.10.0
add address=10.0.20.1/24 interface=vlan20 network=10.0.20.0
add address=10.0.0.1/30 interface=ether3 network=10.0.0.0

/ip dhcp-relay
add dhcp-server=10.0.99.10 disabled=no interface=vlan10 local-address=10.0.10.1 name=relay10
add dhcp-server=10.0.99.10 disabled=no interface=vlan20 local-address=10.0.20.1 name=relay20

/ip route
add disabled=no dst-address=10.0.30.0/24 gateway=10.0.0.2

/system ntp client
set enabled=yes
/system ntp client servers
add address=10.0.99.10

/system logging
add topics=dhcp

```

---

## 5. Configure Router 2

```routeros
/interface vlan
add comment=guests interface=ether2 name=vlan30 vlan-id=30

/ip address
add address=10.0.0.2/30 interface=ether1 network=10.0.0.0
add address=10.0.30.1/24 interface=vlan30 network=10.0.30.0

/ip dhcp-relay
add dhcp-server=10.0.99.10 disabled=no interface=vlan30 local-address=10.0.30.1 name=relay30

/ip route
add disabled=no dst-address=0.0.0.0/0 gateway=10.0.0.1

/system ntp client
set enabled=yes
/system ntp client servers
add address=10.0.99.10
```

---

## 6. GNS3 Notes

A few things that tripped me up:

- The Rocky VM is attached using a custom VMware VMnet.
- GNS3 Ethernet switches are configured through **Right Click → Configure**.
- Every client-facing port is configured as an access port in the appropriate VLAN.
- Starting devices in the right order helps:
  1. Routers
  2. Rocky VM
  3. Clients

---

## Infrastructure Services

Once DHCP was working reliably, I started turning the Rocky server into a small infrastructure box for the entire lab.

Instead of only providing DHCP, the server now handles:

- DHCP using Kea
- DNS using Unbound
- NTP using Chrony

This means every device in the topology can get an IP address, resolve names, and synchronize its clock from a single Linux server.

### Network Services

| Service | Software | Address |
|----------|----------|----------|
| DHCP | Kea DHCP | 10.0.99.10 |
| DNS | Unbound | 10.0.99.10 |
| NTP | Chrony | 10.0.99.10 |

---

### NTP Configuration (Chrony)

After getting DHCP working, I wanted consistent timestamps across the lab. Having routers, servers, and clients all agree on the time makes troubleshooting a lot easier, especially when you're comparing logs.

Enable and start Chrony:

```bash
sudo systemctl enable --now chronyd
```

Add the following to `/etc/chrony.conf`:

```conf
server 0.gr.pool.ntp.org iburst

allow 10.0.0.0/16
local stratum 10
```

Allow NTP through the firewall:

```bash
sudo firewall-cmd --permanent --add-service=ntp
sudo firewall-cmd --reload
```

### MikroTik NTP Clients

```routeros
/system/ntp/client/set enabled=yes servers=10.0.99.10
/system/ntp/client/print
```

### Verify

```routeros
/system/ntp/client/print status
```

---

### DNS Configuration (Unbound)

Remembering IP addresses gets old quickly, so I installed Unbound to provide local DNS records for lab devices while forwarding internet queries upstream.

Configuration file:

```text
/etc/unbound/conf.d/lab.conf
```

```yaml
server:
    interface: 0.0.0.0
    port: 53

    access-control: 127.0.0.0/8 allow
    access-control: 10.0.0.0/16 allow

    hide-identity: yes
    hide-version: yes

    local-zone: "lan.com." static

    local-data: "keavm.lan.com. IN A 10.0.99.10"
    local-data: "r1.lan.com. IN A 10.0.0.1"
    local-data: "r2.lan.com. IN A 10.0.0.2"

    local-data-ptr: "10.0.99.10 keavm.lan.com."
    local-data-ptr: "10.0.0.1 r1.lan.com."
    local-data-ptr: "10.0.0.2 r2.lan.com."

    private-address: 10.0.0.0/16

forward-zone:
    name: "."
    forward-addr: 1.1.1.1
    forward-addr: 8.8.8.8
```

Enable DNS and start Unbound:

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload

sudo systemctl enable --now unbound
```

### Verify

```bash
dig r1.lan.com @10.0.99.10
dig cloudflare.com @10.0.99.10
ping cloudflare.com
```

Because the DHCP server advertises `10.0.99.10` as the DNS server, clients automatically use Unbound for both local and internet name resolution.

---

## Verification

### From a Client

```text
ip dhcp
show ip

ping 10.0.10.1
ping 10.0.99.10
```

### From the Kea Server

```bash
sudo systemctl status kea-dhcp4
sudo ss -ulnp | grep :67
sudo tail -f /var/log/kea/kea-dhcp4.log
cat /var/lib/kea/kea-leases4.csv
```

### From the Router

```routeros
/log print follow
/ip dhcp-relay print detail
```

---

## Troubleshooting

These are real issues I ran into while building the lab.

| Symptom | Cause | Fix |
|----------|----------|----------|
| Rocky interface shows `disconnected` | No connection profile | Create a static profile using `nmtui` |
| DHCP requests fail but pings work | Relay bound to the wrong interface | Recreate the relay on the client-facing interface |
| Host unreachable | Interface IP configured on the wrong port | Verify IP assignments |
| `bridge 'ethernet0.vnet' already exist` | Stale uBridge state | Remove links and restart GNS3 processes |
| `vnet ethernet0.vnet not in VMX file` | VM configured with NAT | Use a custom VMnet |
| `No VMnet interface available` | Missing host adapter | Enable a host virtual adapter |
| VMware `Internal error` | Damaged `.vmx` file | Remove lock files and repair VMX |

### Biggest Lessons Learned

- Don't let GNS3 automatically rewrite VMware adapter settings.
- A successful ping only proves Layer 3 connectivity.
- Packet captures save hours of guessing.
- DHCP troubleshooting is much easier when working from the client outward.
- Logs usually tell the truth long before diagrams do.

---

## Repository Layout

```text
.
├── README.md
├── screenshots/
├── configs/
│   ├── r1.txt
│   ├── r2.txt
│   ├── unbound.conf
│   └── kea-dhcp4.conf
└── gns3/
```

---

## Roadmap

- [x] Stage 1: Kea DHCP, one MikroTik relay, and three clients
- [x] Stage 2: VLAN 10 and VLAN 20 on r1 with a trunk to the switch
- [x] Stage 3: Second router (r2), VLAN 30, and DHCP relay across a routed link
- [x] Stage 4: Unbound DNS, Chrony NTP, and internet access
- [ ] Stage 5: Static reservations and PXE booting over TFTP

---

## What I Learned

This project taught me a lot more than just how to hand out IP addresses.

- How DHCP relays work across routed networks
- How Kea uses relay information to identify client subnets
- VLAN configuration and MikroTik RouterOS syntax
- Static routing between sites
- DNS and NTP deployment using Unbound and Chrony
- Rocky Linux networking with `nmtui`
- VMware and GNS3 integration
- Packet-level troubleshooting using captures and logs

The biggest takeaway was that a successful ping doesn't necessarily mean a service is working. Most of the answers ended up being hidden somewhere in a relay configuration, routing table, packet capture, or log file. Learning how to systematically find those answers was probably more valuable than getting DHCP working in the first place.
