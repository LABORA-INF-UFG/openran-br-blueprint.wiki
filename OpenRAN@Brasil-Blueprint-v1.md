We illustrate Blueprint v1 features below.

![Blueprint v1](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/blueprint_v1.png)

**Features**
- OSC's Near-RT RIC platform running as a Kubernetes cluster
- Local Docker Registry container for pushing Docker images
- Local Helm Chart Repository (chartmuseum) container for pushing Helm charts
- OSC's DMS_CLI tool for managing xApps
- RAN simulator: a simulator for E2 nodes

**Softwares**
- Ubuntu Server 20.04
- Kubernetes v1.16.0 (no sudo)
- Helm v3.5.4
- Docker  v20.10.21 (no sudo)
- OSC's Near-RT RIC Release H
- DMS_CLI v1.0.0 (xapp_onboarder)


## Requirements
The OpenRAN@Brasil Blueprint v1 virtual machine requires:
- RAM: 6 GB (recommended)
- CPU: 2 vCPU (minimum)
- Storage: 30 GB (recommended)

## Get started

Download the desired OpenRAN@Brasil Blueprint v1 virtual machine image:
- [Virtual Machine Manager Image](https://drive.google.com/file/d/1Cyoeh-EaBP3hUTexyEqJ7peDKdp-8VaB/view?usp=drive_link)
- [VirtualBox Image](https://drive.google.com/file/d/10mjJSsHAQkwY9pi-2ka-fBxPXdPz3bfr/view?usp=drive_link)

Install the downloaded image following the respective guide:
- [Virtual Machine Manager Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/Virtual-Machine-Manager-Deployment)
- [VirtualBox Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/VirtualBox-Deployment-v1)

Validate the deployment by deploying xApps:
- [Blueprint v1 - xApp Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/Blueprint-v1-%E2%80%90-xApp-Deployment)
