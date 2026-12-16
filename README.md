# Rocky Linux Kea DHCP Server hosting UnBound DNS, NTP and PXE Boot (GNS3)

This lab started as a simple "can I get Kea DHCP working with a MikroTik relay?" project and gradually evolved into a small multi-site network with VLANs, centralized DHCP, DNS, NTP, and PXE booting.

The goal was to understand how DHCP relays actually work across routed networks instead of simply following a guide. Along the way I broke plenty of things, learned how to troubleshoot them, and ended up with a much better understanding of MikroTik RouterOS, Kea DHCP, GNS3, and Linux networking (nmtui).

## Lab Demo

### PXE Network Boot -> tcpdump port 69 or port 80 (TFTP/HTTP)

<img width="800" height="381" alt="17bb2223-76a1-4f0b-90ed-3b8c33fabe52" src="https://github.com/user-attachments/assets/eb67b13b-437d-400f-a5e0-157143f276b8" />

**Current Status:** Stage 5 Complete ✅  
(Multi-VLAN DHCP relay, branch connectivity, Unbound DNS, Chrony NTP, internet access, and PXE booting.)

---

## What This Lab Does

- Centralized DHCP using Kea DHCP on Rocky Linux
- DHCP relays using MikroTik CHR routers
- Multiple VLANs served from a single DHCP server
- Branch site connected over a routed link
- Centralized DNS using Unbound
- Centralized NTP using Chrony
- PXE boot deployment support
- Built entirely inside GNS3
- Tested and troubleshooted using packet captures and logs

---

## Topology

<img width="1073" height="668" alt="image" src="https://github.com/user-attachments/assets/28395120-91f3-421d-a76a-6ba0bff7a130" />


---

## IP Plan

| Network | Subnet | Gateway | Notes |
|----------|----------|----------|----------|
| Services (Kea VM) | 10.0.99.0/24 | 10.0.99.1 (r1 ether1) | Kea server is 10.0.99.10 |
| Users | 10.0.10.0/24 | 10.0.10.1 (r1 VLAN10) | DHCP pool 10.0.10.100-10.0.10.200 |
| Staff | 10.0.20.0/24 | 10.0.20.1 (r1 VLAN20) | DHCP pool 10.0.20.100-10.0.20.200 |
| Guests | 10.0.30.0/24 | 10.0.30.1 (r2 VLAN30) | DHCP pool 10.0.30.100-10.0.30.200 |

Addresses `.2` through `.99` are intentionally reserved for infrastructure devices, servers, printers, access points, and future lab expansion.

---

## How the DHCP Relay Works

One of the primary goals of this project was understanding how DHCP functions across routed networks.

A DHCP client initially sends a broadcast packet, but routers do not forward broadcasts between networks. Without a relay, a DHCP server located on a different subnet would never receive the request.

The process works like this:

1. A client broadcasts a DHCP Discover.
2. The router receives the broadcast on the client VLAN.
3. The router forwards it as a unicast packet to the Kea server.
4. The router inserts its interface address (`giaddr`) into the request.
5. Kea determines which subnet should be used based on that relay address.
6. Kea replies to the relay.
7. The relay forwards the response back to the client.

For this to work correctly, Kea requires:

- A matching `subnet4` definition
- A valid return route to the relay
- The relay interface address to fall within the configured subnet

---

## Components

| Component | Role | Version |
|------------|------------|------------|
| Rocky Linux | DHCP, DNS, NTP, PXE services | 10.3 |
| MikroTik CHR | Routing and DHCP relay | RouterOS CHR |
| GNS3 | Network simulation platform | Current |
| VPCS | Test clients | Included with GNS3 |
| VMware Workstation | Rocky Linux VM hosting | Current |

---

# Setup

## 1. Configure the Rocky Linux VM

I configured a static address using `nmtui`.

```text
IP Address: 10.0.99.10
Gateway:   10.0.99.1
```

This machine became the central infrastructure server for the lab.

---

## 2. Install Kea DHCP

```bash
sudo dnf install kea -y

sudo firewall-cmd --permanent --add-service=dhcp
sudo firewall-cmd --reload
```

---

## 3. Configure Kea

Configuration file:

```text
/etc/kea/kea-dhcp4.conf
```

A copy is also included in the `configs/` directory.

Validate the configuration before restarting the service:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

One of the most interesting parts of the project was watching the DHCP DORA process (Discover, Offer, Request, Acknowledge) happen live while testing clients.

![DHCP DORA Process](https://github.com/user-attachments/assets/34ccddc7-5c1b-436f-81fa-96747c44c387)

### Notes

- `dhcp-socket-type: udp` is used because all DHCP requests reach Kea through a relay.
- The lab domain is `lan.com`.
- The DHCP server advertises itself as the DNS server.
- DNS is provided by Unbound running on the same Rocky Linux VM.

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

A few things that tripped me up while building the lab:

- The Rocky VM is attached using a custom VMware VMnet.
- GNS3 Ethernet switches are configured through **Right Click → Configure**.
- Client-facing switch ports are configured as access ports in the correct VLAN.
- Starting devices in the right order helps:
  1. Routers
  2. Rocky VM
  3. Clients

---

## Infrastructure Services

Once DHCP was working reliably, I turned the Rocky server into a small infrastructure platform for the entire lab.

Instead of only providing DHCP, the server now handles:

- DHCP using Kea
- DNS using Unbound
- NTP using Chrony

This allows every device in the environment to obtain an IP address, resolve names, and synchronize time from a single Linux server.

### Network Services

| Service | Software | Address |
|----------|----------|----------|
| DHCP | Kea DHCP | 10.0.99.10 |
| DNS | Unbound | 10.0.99.10 |
| NTP | Chrony | 10.0.99.10 |

---

### NTP Configuration (Chrony)

After getting DHCP working, I wanted consistent timestamps across the lab. Having routers, servers, and clients all agree on the time makes troubleshooting significantly easier.

```bash
sudo systemctl enable --now chronyd
```

Add to `/etc/chrony.conf`:

```conf
server 0.gr.pool.ntp.org iburst

allow 10.0.0.0/16
local stratum 10
```

```bash
sudo firewall-cmd --permanent --add-service=ntp
sudo firewall-cmd --reload
```

### MikroTik NTP Clients

```routeros
/system/ntp/client/set enabled=yes servers=10.0.99.10
/system/ntp/client/print
```

---

### DNS Configuration (Unbound)

Remembering IP addresses gets old quickly, so I deployed Unbound to provide local DNS records while forwarding internet requests upstream.

```bash
dig r1.lan.com @10.0.99.10
dig cloudflare.com @10.0.99.10
ping cloudflare.com
```

Because DHCP advertises `10.0.99.10` as the DNS server, clients automatically use Unbound for both internal and internet name resolution.

---

## PXE Boot Deployment

Once the core network services were stable, I extended the lab to support PXE booting.

The Rocky Linux server now provides DHCP, DNS, NTP, and PXE-related services from a centralized platform, allowing systems to boot and install operating systems directly across the network.

### PXE Components

| Service | Software |
|----------|----------|
| DHCP | Kea DHCP |
| DNS | Unbound |
| NTP | Chrony |
| PXE/TFTP | See Guide Below |

### PXE Boot Guide

Full deployment guide:

```bash
dnf install -y tftp-server httpd syslinux-tftpboot
systemctl enable --now tftp.socket httpd

#MOUNT and COPY rocky images
mkdir -p /mnt/iso /var/www/html/rocky10 /var/lib/tftpboot/rocky10/EFI/BOOT
mount -o loop /path/to/Rocky-10-x86_64-dvd.iso /mnt/iso
cp -av /mnt/iso/. /var/www/html/rocky10/
cp /mnt/iso/images/pxeboot/{vmlinuz,initrd.img} /var/lib/tftpboot/rocky10/
cp -av /mnt/iso/EFI/BOOT/* /var/lib/tftpboot/rocky10/EFI/BOOT/

#ADD THIS TO /var/lib/tftpboot/rocky10/EFI/BOOT/grub.cfg >>

set timeout=5

menuentry 'Rocky 10 Automated Install (Kickstart)' {
    linuxefi /rocky10/vmlinuz inst.repo=http://10.0.30.10/rocky10/BaseOS inst.ks=http://10.0.30.10/ks/ks.cfg ip=dhcp
    initrdefi /rocky10/initrd.img
}

#ADD Firewall Entries for http and tftp >>
firewall-cmd --add-service=tftp --add-service=http --permanent
firewall-cmd --reload

#RESTORE SELinux Contexts to serve properly
restorecon -Rv /var/lib/tftpboot /var/www/html
```


### Why I Added PXE

- Automated operating system deployment
- Centralized provisioning
- Hands-on experience with network booting
- Better understanding of enterprise imaging workflows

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

These are real issues I encountered while building the environment.

| Symptom | Cause | Fix |
|----------|----------|----------|
| Rocky interface shows `disconnected` | No connection profile | Create a static profile using `nmtui` |
| DHCP requests fail but pings work | Relay bound to wrong interface | Recreate relay on correct client-facing interface |
| Host unreachable | Interface configured on wrong port | Verify IP assignments |
| `bridge 'ethernet0.vnet' already exist` | Stale uBridge state | Remove links and restart GNS3 processes |
| `vnet ethernet0.vnet not in VMX file` | VM configured with NAT | Use a custom VMnet |
| `No VMnet interface available` | Missing host adapter | Enable a host virtual adapter |
| VMware `Internal error` | Damaged `.vmx` file | Remove lock files and repair VMX |

### Biggest Lessons Learned

- Don't let GNS3 automatically rewrite VMware adapter settings.
- A successful ping only proves Layer 3 connectivity.
- Packet captures save hours of guessing.
- DHCP troubleshooting is easier when working from the client outward.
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

## Skills Demonstrated

- DHCP relay architecture
- MikroTik RouterOS administration
- VLAN implementation
- Inter-VLAN routing
- Static routing
- Rocky Linux administration
- Kea DHCP deployment
- Unbound DNS deployment
- Chrony NTP deployment
- PXE boot deployment
- Packet capture analysis
- Network troubleshooting
- GNS3 lab design

---

## Roadmap

- [x] Stage 1: Kea DHCP, one MikroTik relay, and three clients
- [x] Stage 2: VLAN 10 and VLAN 20 on r1 with a trunk to the switch
- [x] Stage 3: Second router (r2), VLAN 30, and DHCP relay across a routed link
- [x] Stage 4: Unbound DNS, Chrony NTP, and internet access
- [x] Stage 5: PXE booting over TFTP
- [ ] Stage 6: RSYSLOG Centralized logs to server from r1,r2,Kea,Unbound,NTP(Chronyd)

---

This project started as a DHCP relay experiment and ended up becoming a small multi-service network environment with centralized DHCP, DNS, NTP, and PXE infrastructure. It turned into one of the most educational networking labs I've built and gave me a much deeper understanding of how enterprise-style services interact across routed networks.
