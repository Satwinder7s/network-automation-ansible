# Lab Topology

All playbooks in this repository were developed and tested against a virtual network lab running in **GNS3** (can also be replicated in **EVE-NG**).

## Topology Diagram

```
                    ┌──────────────┐
                    │  Ansible     │
                    │  Control Node│
                    │ 192.168.1.100│
                    └──────┬───────┘
                           │ Management Network (VLAN 10)
              ┌────────────┴────────────┐
              │                         │
       ┌──────┴──────┐          ┌──────┴──────┐
       │ core-rtr-01 │──────────│ core-rtr-02 │
       │  .1 (OSPF)  │  Area 0  │  .2 (OSPF)  │
       └──────┬──────┘          └──────┬──────┘
              │                        │
       ┌──────┴──────┐                 │
       │ dist-sw-01  │                 │
       │  .10        │                 │
       └──┬──────┬───┘                 │
          │      │                     │
   ┌──────┴──┐ ┌┴─────────┐    ┌──────┴──────┐
   │access-  │ │access-   │    │ (future     │
   │sw-01    │ │sw-02     │    │  expansion) │
   │ .20     │ │ .21      │    │             │
   └─────────┘ └──────────┘    └─────────────┘
```

## Devices

| Hostname     | Role          | Image               | IP Address   |
|-------------|---------------|----------------------|-------------|
| core-rtr-01 | Core router   | Cisco IOSv 15.9     | 192.168.1.1 |
| core-rtr-02 | Core router   | Cisco IOSv 15.9     | 192.168.1.2 |
| dist-sw-01  | Distribution  | Cisco IOSvL2 15.2   | 192.168.1.10|
| access-sw-01| Access switch | Cisco IOSvL2 15.2   | 192.168.1.20|
| access-sw-02| Access switch | Cisco IOSvL2 15.2   | 192.168.1.21|

## Reproducing This Lab

1. Install [GNS3](https://www.gns3.com/) or [EVE-NG](https://www.eve-ng.net/)
2. Import Cisco IOSv and IOSvL2 images
3. Build the topology as shown above
4. Assign management IPs from the 192.168.1.0/24 range
5. Ensure the Ansible control node can SSH to all devices
6. Run playbooks from the repository root

## Notes

- The management network (VLAN 10, 192.168.1.0/24) is used for Ansible connectivity
- OSPF is configured on the core routers across Area 0
- The lab mirrors a simplified ISP access/distribution/core architecture
- All credentials are stored in Ansible Vault (not committed to this repo)
