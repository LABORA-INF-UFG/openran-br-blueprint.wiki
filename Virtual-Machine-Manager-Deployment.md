## Requirements

**Packets for LibVirt installation**
- virt-manager 
- qemu-kvm 
- libvirt-daemon-system 
- libvirt-clients 
- bridge-utils

## Deploying VM

Next, we show how to deploy the virtual machine using the `Virt-Manager GUI`.

### 1st Step - Unzip the VM Image
Unzip the downloaded VM image.

``` bash
unzip <download_image_zip_file>
```

This will extract a `.qcow2` file, which is used as a VM image.

### 2nd Step - Open Virtual Machine Manager

Start the `virt-Manager` with sudo privileges.

### 3rd Step - Create the virtual machine

In the `virt-Manager` main window, started with sudo privileges.

Select the option `New Virtual Machine` under the `File` menu.

Mark the option `Import existing disk image` before forwarding.

![new vm](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/0-vm-install.jpg)

Then, browse and select the extracted `.qcow2` file.

![choose image](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/1-vm-install.jpg)

You may need to add a new `Pool` by clicking in the `+` button marked with 0 in the image above.

Next, set the operating system as `Ubuntu 20.04`, and advance.

![choose os](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/2-vm-install.jpg)

In the next screen choose the amount of memory and vCPUs for the VM and go forward.

Now, name your VM and select a virtual network to connect your VM. 

In "Network selection", you can select the virtual network of your choice.

![finish](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/5-vm-finish.jpg)

### 4th Step - Accessing the virtual machine

In order to access the VM, use the default user.
``` bash
username: openran-br
password: openran-br
```

Inside the VM terminal, you can get its IP address by executing:
```bash
ip a | grep eth0
```

To access the VM via SSH, you can use its IP address and the default user.
```bash
ssh openran-br@<vm_ip>
```

### 5th Step - Apply the patch

Go to the patch directory in the vm.

```bash
cd openran-br-blueprint/blueprint_v1/patch/
```

To apply the patch, execute the `e2sim_update.sh` bash script.

```bash
sudo bash e2sim_update.sh
```

After finishing the patch, check if 2 pod instances of E2Sim were created using the following command.

```bash
kubectl get pods -A | grep e2sim
```

If the patch was successfully applied, you should see something similar to this:

![VM e2sim](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-e2sim.png)

To finish the patch process, reboot the vm.

```bash
sudo reboot
```

The initialization of E2Term must be completed before E2Sim can begin to operate. To verify the status of the E2Term, use the following command:

```bash
kubectl get pods -A | grep e2term
```
![VM e2term Ready](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-e2term-ready.png)

When E2Term finishes its initialization (i.e. Ready Check 1/1 - Running) as shown above. You can verify the logs of each E2Sim to see if it started with success.

```bash
kubectl get pods -A 
```

```bash
kubectl logs e2simid1-e2sim-helm-xxxxxxxxxx-zzzzz -n ricplt
kubectl logs e2simid2-e2sim-helm-xxxxxxxxxx-zzzzz -n ricplt
```

If all processes executed successfully, the final log entry should display "[E2AP] Received SETUP-RESPONSE-SUCCESS", as illustrated below:
![VM e2sim success](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-e2sim-success.png)

### Next Steps

If you encountered any problem, check possible solutions:
- [Common Problem Solutions](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/Common-Problem-Solutions)

Validate the deployment by deploying xApps:
- [Blueprint v1 - xApp Deployment](https://github.com/LABORA-INF-UFG/openran-br-blueprint/wiki/Blueprint-v1-%E2%80%90-xApp-Deployment)