We illustrate Blueprint v0 features below.

![Blueprint v0](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/blueprint_v0.png)

**Features**
- OSC's Near-RT RIC platform running as a Kubernetes cluster
- Local Docker Registry container for pushing Docker images
- Local Helm Chart Repository (chartmuseum) container for pushing Helm charts
- OSC's DMS_CLI tool for managing xApps

**Softwares**
- Ubuntu Server 20.04
- Kubernetes v1.16.0 (no sudo)
- Helm v3.5.4
- Docker  v20.10.21 (no sudo)
- OSC's Near-RT RIC Release H
- DMS_CLI v1.0.0 (xapp_onboarder)

## Requirements
The OpenRAN@Brasil Blueprint v0 virtual machine requires:
- RAM: 6 GB (recommended)
- CPU: 2 vCPU (minimum)
- Storage: 20 GB (recommended)

## Get started

Download the desired OpenRAN@Brasil Blueprint v0 virtual machine image:
- [Virtual Machine Manager Image](https://drive.google.com/file/d/1imKhdFbmxiMEOmIIbjUADWkDAYGTh2gI/view?usp=drive_link)
- [VirtualBox Image](https://drive.google.com/file/d/17vVi04MbaEYw-WCJUPb4mZ3NbQ2I0bik/view?usp=sharing)

Install the downloaded image following the respective guide:
- [Virtual Machine Manager Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/Virtual-Machine-Manager-Deployment)
- [VirtualBox Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/VirtualBox-Deployment)

Validate the deployment by deploying xApps:
- [Blueprint v0 - xApp Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/Blueprint-v0-%E2%80%90-xApp-Deployment)

## VM access
- To access the VM, use the default username and password:
``` bash
username: openran-br
password: openran-br
```
