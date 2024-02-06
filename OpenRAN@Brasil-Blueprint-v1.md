We illustrate Blueprint v1 features below.

![Blueprint v1](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/blueprint_v1.png)

**Features**
- OSC's Near-RT RIC platform running as a Kubernetes cluster
- Local Docker Registry container for pushing Docker images
- Local Helm Chart Repository (chartmuseum) container for pushing Helm charts
- OSC's DMS_CLI tool for managing xApps
- E2 SIM: an E2 simulator representing one gNB

**Softwares**
- Ubuntu Server 20.04
- Kubernetes v1.16.0 (no sudo)
- Helm v3.5.4
- Docker  v20.10.21 (no sudo)
- OSC's Near-RT RIC Release H
- DMS_CLI v1.0.0 (xapp_onboarder)

## Get started

Follow one of the guides to deploy the OpenRAN@Brasil Blueprint v1 virtual machine:
- [Virtual Machine Manager Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/Virtual-Machine-Manager-Deployment)
- or [VirtualBox Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/VirtualBox-Deployment)
