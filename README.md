# Rocky Linux Kea DHCP server with a MikroTik relay (GNS3)

A small network lab where one Rocky Linux server runs Kea DHCP and a MikroTik CHR router relays DHCP requests. Virtual PCs get their addresses from the central server across a routed hop.

**Status:** Stage 3 complete (2 routers, 2 switches, 3 vlans configured). See [Roadmap](#roadmap).

## Topology

<img width="1035" height="665" alt="image" src="https://github.com/user-attachments/assets/b45e7851-c189-42c2-8997-388bbee51250" />

## IP plan

| Network | Subnet | Gateway | Notes |
|---|---|---|---|
| Services (Kea VM) | 10.0.99.0/24 | 10.0.99.1 (r1 ether1) | Kea server is 10.0.99.10, static |
| Users | 10.0.10.0/24 | 10.0.10.1 (r1 ether2) | DHCP pool 10.0.10.100 to 10.0.10.200 |
| Staff | 10.0.20.0/24 | 10.0.20.1 | DHCP pool 10.0.20.100 to 10.0.20.200 |
| Guests | 10.0.30.0/24 | 10.0.30.1 | DHCP pool 10.0.30.100 to 10.0.30.200 |

Addresses .2 to .99 in the client subnet are left free for static devices.

## How the DHCP relay works

A client asks for an address with a broadcast, and routers do not forward broadcasts. The router is therefore configured as a DHCP relay:

1. A client broadcasts a DHCP Discover.
2. r1 receives it on ether2 and forwards it to Kea as a unicast packet, stamping in its own client-side address (10.0.10.1).
3. Kea uses that address to select the matching subnet (10.0.10.0/24) and replies to the relay.
4. r1 passes the reply back to the client.

Kea needs two things for this to work: a `subnet4` block that contains the relay address, and a route back to the relay (the VM's default gateway is r1).

## Components and versions

| Component | Role | Version |
|---|---|---|
| Rocky Linux | Kea DHCP server (VMware) | 10.3 |
| MikroTik CHR | Router and DHCP relay | fill in with `/system resource print` |
| GNS3 | Lab environment | fill in from Help, About |
| VPCS | Client PCs | built into GNS3 |

## Setup

### 1. Rocky VM network

I configured a static ip on the Kea-DHCP-VM through nmtui: 10.0.99.10 with GW 10.0.99.1

### 2. Install Kea and allow DHCP through the firewall

```bash
sudo dnf install kea -y
sudo firewall-cmd --permanent --add-service=dhcp
sudo firewall-cmd --reload
```

### 3. Kea configuration

`/etc/kea/kea-dhcp4.conf` (also in `configs/rocky/`):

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
        "pools": [ { "pool": "10.0.10.100 - 10.0.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "10.0.10.1" }
        ]
      },
      {
        "id": 20,
        "subnet": "10.0.20.0/24",
        "pools": [ { "pool": "10.0.20.100 - 10.0.20.200" } ],
        "option-data": [
          { "name": "routers", "data": "10.0.20.1" }
        ]
      },
      {
        "id": 30,
        "subnet": "10.0.30.0/24",
        "pools": [{ "pool": "10.0.30.100 - 10.0.30.200" }],
        "option-data": [{
          "name": "routers", "data": "10.0.30.1"
        }]
      }
    ],

    "loggers": [
      {
        "name": "kea-dhcp4",
        "output_options": [
          { "output": "/var/log/kea/kea-dhcp4.log" }
        ],
        "severity": "INFO"
      }
    ]
  }
}
```

Notes:

- `dhcp-socket-type: udp` is used because every client is behind a relay.
- The `domain-name` is `lan.com`. 
- - The `domain-name-servers` option points at the Kea VM. A DNS service (Unbound) is planned but not set up yet.

Always validate before restarting:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```
The fun part is watching the DORA (Discover, Offer, Request, Acknowledge) request live through the linux server...
<img width="666" height="222" alt="dora" src="https://github.com/user-attachments/assets/34ccddc7-5c1b-436f-81fa-96747c44c387" />

### 4. Router configuration (MikroTik CHR)

Exported config (also in `configs/r1.txt`):

```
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
/system logging
add topics=dhcp
```

### Router2 Config:
```
/interface vlan
add comment=guests interface=ether2 name=vlan30 vlan-id=30
/ip address
add address=10.0.0.2/30 interface=ether1 network=10.0.0.0
add address=10.0.30.1/24 interface=vlan30 network=10.0.30.0
/ip dhcp-client
add interface=ether1 name=client1
/ip dhcp-relay
add dhcp-server=10.0.99.10 disabled=no interface=vlan30 local-address=10.0.30.1 name=relay30
/ip route
add disabled=no dst-address=0.0.0.0/0 gateway=10.0.0.1

```

### 5. GNS3 notes

- The Kea VM is a VMware VM node. Its network adapter is set to a custom VMnet in VMware (see troubleshooting).
- The GNS3 Ethernet switch has no console. Configure it through right-click, Configure. All used ports are `access` with the same VLAN (1).
- Start the router first, then the Kea VM, then the PCs. Start nodes from GNS3, not from VMware.

## Verify

On a VPCS client:

```
ip dhcp
show ip
ping 10.0.10.1
ping 10.0.99.10
```

The client should get an address between 10.0.10.100 and 10.0.10.200 with gateway 10.0.10.1.

On the Kea VM:

```bash
sudo systemctl status kea-dhcp4
sudo ss -ulnp | grep :67
sudo tail -f /var/log/kea/kea-dhcp4.log
cat /var/lib/kea/kea-leases4.csv
```

On the router:

```
/log print follow
/ip dhcp-relay print detail
```

BONUS

I also set up KeaRelayVM (10.0.99.10) as an NTP and DNS server for the whole topology.

1. NTP Server Configuration (chronyd)

On KeaRelayVM:
Enable chronyd and add the following to /etc/chrony.conf:
bash
systemctl enable --now chronyd
text
server 0.gr.pool.ntp.org iburst
allow 10.0.0.0/16
local stratum 10

Allow NTP through the firewall:
bash
firewall-cmd --add-service=ntp --permanent
firewall-cmd --reload
On r1/r2 (MikroTik CHR):
routeros
/system/ntp/client/set enabled=yes servers=10.0.99.10
/system/ntp/client/print   # to confirm

2. Unbound DNS Configuration

I configured Unbound DNS on KeaRelayVM for local name resolution and upstream forwarding.
/etc/unbound/conf.d/lab.conf:
yaml
server:
    interface: 0.0.0.0
    port: 53

    # Who can ask
    access-control: 127.0.0.0/8 allow
    access-control: 10.0.0.0/16 allow

    # Hide server info
    hide-identity: yes
    hide-version: yes

    # Local zone & records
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
Χρησιμοποιήστε τον κώδικα με προσοχή.
Apply firewall rules, enable the service, and test:
bash
firewall-cmd --add-service=dns --permanent
firewall-cmd --reload
systemctl enable --now unbound
ping cloudflare.com

## Troubleshooting

These are the problems I actually hit while building this, and how I found them.

| Symptom | Cause | Fix |
|---|---|---|
| Rocky interface shows `disconnected`, only loopback has an IP | No connection profile for the interface | Create a static profile with `nmtui`, make sure the link is cabled and both nodes are running |
| Client says no DHCP server found, but pings work | The relay was bound to the wrong router port (ether1 instead of the switch-facing ether2) | Recreate the relay with `interface=` set to the port the clients are on. Identify ports with `/interface print stats` and watch which RX counter increases |
| Host not reachable from a PC | The interface IP was on the wrong port | Set the correct interface IP and all PC ports to `access` with the same VLAN, check `/ip address print` |
| `bridge 'ethernet0.vnet' already exist` (uBridge) | Stale uBridge state after a crash or a redrawn link | Stop nodes, delete the link, end leftover `ubridge.exe` and `gns3server.exe` in Task Manager, reopen GNS3, redraw the link |
| `vnet ethernet0.vnet not in VMX file` | The VM's adapter was NAT, not a custom VMnet | Power off the VM, set the adapter to a custom VMnet in VMware, then redraw the link |
| `No VMnet interface available between vmnet2 and vmnet19` | GNS3 cannot see VMnets that have no host adapter | In the VMware Virtual Network Editor, add the VMnet with "Connect a host virtual adapter" ticked and the local DHCP service off, then restart GNS3 |
| VMware says `Internal error` opening the VM |  At faultw as a damaged `.vmx` after GNS3 edited it | Close everything, delete the `.lck` folders, check the `.vmx` for duplicated `ethernet0` lines. Back up the folder first |

Lessons learned:

- Do not tick "Allow GNS3 to override non custom VMware adapter". It rewrites the VM's `.vmx` and broke the VM once. Set the adapter by hand in VMware instead.
- A successful ping only proves layer 3. Use `tcpdump -ni any port 67 or port 68` on the server and a GNS3 packet capture on the link to see where a DHCP exchange stops.
- Work outward from the client: client to router, router to server, relay config, then Kea.

## Repo layout

```
.
├── README.md
├── screenshots/            topology diagram, screenshots
├── configs/         r1.txt, r2.txt, kea-dhcp4.conf
├── gns3/          gns3 files
```

## Roadmap

- [x] Stage 1: Kea DHCP, one MikroTik relay, three clients
- [x] Stage 2: VLAN 10 and 20 on r1 with a trunk to the switch, a second Kea subnet
- [x] Stage 3: second router (r2), VLAN 30 at the branch, relay across the routed link (its a static route to r1)
- [x] Stage 4: Unbound DNS, internet access via NAT
- [ ] Stage 5: Static Reservations + PXE served over TFTP for Zombie VMs!

## What I learned:
  Subnet Masks, MikroTik Router Syntax, GNS3 Layouts, nmtui, how to configure Kea-DHCP4 and how to troubleshoot VM Network Cards as well as IP Routes..
