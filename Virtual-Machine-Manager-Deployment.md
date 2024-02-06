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