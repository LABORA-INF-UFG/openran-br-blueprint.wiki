We illustrate Blueprint v2 features below.

![Blueprint v2](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/blueprint_v2.png)

**Features**
- OSC's Near-RT RIC platform running as a Kubernetes cluster
- Local Docker Registry container for pushing Docker images
- Local Helm Chart Repository (chartmuseum) container for pushing Helm charts
- OSC's DMS_CLI tool for managing xApps
- GUARA-ns and NORI simulator integrated with OSC's Near-RT RIC as E2 Nodes
- KPM xApp collecting data from both E2 Nodes

**Softwares**
- Ubuntu Server 20.04
- Kubernetes v1.16.0 (no sudo)
- Helm v3.5.4
- Docker  v20.10.21 (no sudo)
- OSC's Near-RT RIC Release H
- DMS_CLI v1.0.0 (xapp_onboarder)

## Requirements
The OpenRAN@Brasil Blueprint v2 virtual machine requires:
- RAM: 6 GB (recommended)
- CPU: 2 vCPU (minimum)
- Storage: 20 GB (recommended)

## Get started

Download the desired OpenRAN@Brasil Blueprint v2 virtual machine image:
- [Virtual Machine Manager Image](https://drive.google.com/file/d/18Q7CWBkVwx5TggJ3SAs7ry2xMn9Qe_ta/view?usp=drive_link)

This document describes how to deploy and run the **OpenRAN@Brasil Blueprint v2** virtual machine and its associated components.

Blueprint image: [Link](https://drive.google.com/file/d/18Q7CWBkVwx5TggJ3SAs7ry2xMn9Qe_ta/view?usp=drive_link)

After downloading and deploying the **Blueprint v2 VM image**, follow the steps below.

---

## 1. Running GUARA-ns

First, initialize the **GUARA-ns RAN simulator**.

```bash
cd ~/GUARA-ns/
helm install guara-ns helm-charts/ran-simulator -n ricplt
```

Wait until the `guara-ns` pod is in the **Running** state. Once the RAN simulator is ready, you can proceed with the KPM xApp deployment.

You can check the pod status with:

```bash
kubectl get pods -n ricplt
```

---

## 2. Deploying the KPM xApp

The KPM xApp configuration files are preconfigured to connect to both E2 Nodes instantiated by **GUARA-ns**.

To deploy the xApp, run:

```bash
cd ~/hw-python-xapp/
bash update.sh
```

---

## 3. Verifying Communication Between GUARA-ns and the xApp

To verify that the xApp is correctly communicating with the E2 Nodes, inspect the xApp pod logs:

```bash
kubectl logs <xApp_POD_NAME> -n ricplt
```

If the xApp is successfully connected, the logs will indicate that E2 Nodes have been discovered and registered.

If an error occurs, the logs will typically report that **no E2 Nodes were found**.

---

## 4. Common Issues and Troubleshooting

### xApp Cannot Find Any E2 Node

If the xApp fails to detect E2 Nodes, perform a clean redeployment by following the steps below.

1. Uninstall the KPM xApp:

   ```bash
   cd ~/hw-python-xapp/
   bash uninstall.sh
   ```

2. Uninstall GUARA-ns:

   ```bash
   helm uninstall guara-ns -n ricplt
   ```

3. Redeploy GUARA-ns and wait for the pod to become ready.

4. Redeploy the KPM xApp as described in Sections 1 and 2.
