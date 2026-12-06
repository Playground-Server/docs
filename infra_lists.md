## Device List And Specification
### Router
| Name | Brand |
| --- | --- |
| Local Mikrotik | RB750Gr3 |
| Internet | Huawei H153-381 (Indosat Hifi) |
| Internet | Neighbor Wifi |

### Nodes
| Hostname | Hardware | Operating system | Storage | CPU / RAM | Purpose |
| --- | --- | --- | --- | --- | --- |
| master-01 | Orange Pi 5 | Ubuntu Server 24.04.1 LTS | 250GB SSD | arm64, 8 cores, 4GB RAM | Kubernetes cluster |
| worker-01 | Raspberry Pi 3B+ | Ubuntu Server 22.04.2 LTS | 16GB microSD (planned upgrade) | arm64, 4 cores, 1GB RAM | Kubernetes cluster for small utility apps |
| worker-02 | Orange Pi 5 | Ubuntu Server 24.04.1 LTS | 250GB SSD | arm64, 8 cores, 4GB RAM | Kubernetes cluster |
| worker-03 | Orange Pi 5 | Ubuntu Server 24.04.1 LTS | 250GB SSD | arm64, 8 cores, 16GB RAM | Kubernetes cluster |
| worker-04 | Lenovo ThinkCentre M710Q | Ubuntu Server 26.04.1 LTS | 128GB SSD, 1TB HDD | amd64, i3-7100, 8GB RAM (upgradeable 1 slot more) | Will used as a storage such as Longhorn and Harbor |
| worker-05 | Lenovo ThinkCentre M710Q | Ubuntu Server 26.04.1 LTS | 128GB SSD | amd64, i5-7500, 4GB RAM (currently 8, added by coworker's RAM 4GB) | Device is still rented to coworkers |

### Application List
| Categories | Applications |
| --- | --- |
| Hardening & CI/CD Tools | Ansible, FluxCD, Github Action |
| Access Control | Warpgate |
| Storage Management | NFS/Longhorn |
| Observability & Alerting | Prometheus Stack, Alertmanager to Discord, Loki |
| Secret Management | Vault and ESO |
| Networking & DNS | Metallb, Nginx Gateway Fabrics, External DNS |
| Certificate Management | cert-manager |