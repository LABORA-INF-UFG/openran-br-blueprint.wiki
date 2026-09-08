We illustrate Blueprint v3 features below.

![Blueprint v3](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/blueprint_v3.png)

**Features**
- OSC's Near-RT RIC platform running as a Kubernetes cluster
- Local Docker Registry container for pushing Docker images
- Local Helm Chart Repository (chartmuseum) container for pushing Helm charts
- OSC's DMS_CLI tool for managing xApps
- GUARA-ns and NORI simulator integrated with OSC's Near-RT RIC as E2 Nodes
- KPM xApp collecting data from both E2 Nodes
- RC xApp setting new polices for both E2 Nodes

**Softwares**
- Ubuntu Server 20.04
- Kubernetes v1.16.0 (no sudo)
- Helm v3.5.4
- Docker  v20.10.21 (no sudo)
- OSC's Near-RT RIC Release H
- DMS_CLI v1.0.0 (xapp_onboarder)

## Requirements
The OpenRAN@Brasil Blueprint v3 virtual machine requires:
- RAM: 6 GB (recommended)
- CPU: 2 vCPU (minimum)
- Storage: 40 GB (recommended)

## Get started

This document describes how to deploy and run the **OpenRAN@Brasil Blueprint v3** virtual machine and its associated components.

Blueprint image: [Link](https://drive.google.com/drive/folders/1LWvco-28h-k7FNc2c35nCj4ePlJhsfag?usp=drive_link)

After downloading and deploying the **Blueprint v3 VM image**, follow the steps below.

---

## 1. Running GUARA-ns

First, initialize the **GUARA-ns RAN simulator**.

```bash
cd ~/GUARA-ns/
go mod tidy
go mod vendor
docker build . -f build/guara-ns/Dockerfile -t labora/guara-ns:v0.11.1
helm install guara-ns helm-charts/guara-ns/ -n ricplt
```

Wait until the `guara-ns` pod is in the **Running** state. Once the RAN simulator is ready, you can proceed with the KPM xApp deployment.

You can check the pod status with:

```bash
kubectl get pods -n ricplt
```

---

## 2. Deploying the Nori
Nori is a module that provides support for ns-3 to connect to the OpenRAN architecture.

To prepare the environment, first build ns-3 using the configuration script:

```bash
cd ~/ns3-dev/
```

```bash
bash config_build_ns3.sh
```
After the build is complete, execute the simulation scenario:

```bash
bash run_nori_sample.sh
```
Open a new terminal: This process will keep running in the current terminal window. Please open a new terminal tab or window to proceed with the rest of this tutorial.

---

## 3. Deploying the KPM xApp

The KPM xApp configuration files are preconfigured to connect to both E2 Nodes instantiated by **GUARA-ns**.

To deploy the xApp, run:

```bash
cd ~/blueprint-xapp/kpm
bash update_xapp.sh
```

---

## 4. Verifying Communication Between GUARA-ns and the xApp

To verify that the xApp is correctly communicating with the E2 Nodes, inspect the xApp pod logs:

```bash
kubectl logs <xApp_POD_NAME> -n ricplt
```

If the xApp is successfully connected, the logs will indicate that E2 Nodes have been discovered and registered.

If an error occurs, the logs will typically report that **no E2 Nodes were found**.

---

## 5. Deploying the RC xApp
> [!NOTE]
> Make sure the KPM xApp is running correctly before deploying RC xApp.

The RC xApp configuration files are preconfigured to connect to both E2 Nodes instantiated by **GUARA-ns**.

To deploy the xApp, run:

```bash
cd ~/blueprint-xapp/rc
bash update_xapp.sh
```

---

## 6. Common Issues and Troubleshooting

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

### Troubleshooting Nori
If you encounter errors during execution, most issues can be resolved by cleaning the build files and running the scripts again:

```bash
./ns3 clean
bash config_build_ns3.sh
bash run_nori_sample.sh
```

## VM access
- To access the VM, use the default username and password:
``` bash
username: openran-br
password: openran-br
```