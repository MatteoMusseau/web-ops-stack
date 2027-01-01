# web-ops-stack

**This repo is part of my buid in public DevOps project**

A local lab for building and testing a small web hosting stack: deployment,
backups and monitoring. It runs on KVM/libvirt virtual machines.

**Status:** early stage. The network and the first VM work. The web stack isn't built yet.

## Lab overview

| Item | Value |
|---|---|
| Hypervisor | KVM/libvirt, system mode (`qemu:///system`) |
| Network | `devops1`, NAT, `192.168.111.0/24` |
| VM | `web1`, Debian 13, `192.168.111.11` (DHCP reservation) |
| Access | SSH keys only, password login disabled |

## Repository layout

```
virsh-xml/
├── network/devops1.xml   # NAT network and DHCP reservation
├── vm/web1.xml           # web1 definition
└── vm/debian13-base.xml  # debian13-base definition (base for cloning, not running)
```

## Project Roadmap

- [x] Persistent NAT network with a fixed IP
- [x] Debian 13 VM (web1) with key-only SSH
- [ ] VM creation script
- [ ] Ansible inventory and hardening role
- [ ] WordPress + MariaDB behind Caddy
- [ ] Backups with tested restores
- [ ] Monitoring and alerts
