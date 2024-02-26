## Deploying VM

### 1st Step - Create the virtual machine

To create the virtual machine, in VirtualBox Manager, select the option "Machine/New..."

![New VM](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-new-vm.png)
           

Fill all the requested information in the new popup windows as follows.

![VM Info](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-name.png)

Choose the desired amount of RAM for the Virtual Machine.

![VM Info](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-ram.png)

Choose the option "Use an existing virtual hard disk file", and locate the downloaded virtual disk image.

![VM Disk 1](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-disk-1.png)

If it does not show as in the following image, click in the button "Add" and locate it in your file system.

![VM Disk 2](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-disk-2.png)

![VM Disk 3](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-disk-3.png)

Click `Create` and wait for the VM to be created.

Before continuing, open the Settings of the created VM, go to Network, and make sure to use Bridged Adapter and choose a network with internet access.

![VM Net](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-net.png)

You may need to increase the vm disk size, to achieve this, access the media management tool and adjust the disk size to a minimum of 30GB by following the steps provided below.

![VM Disk 4](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-disk-4.png)

![VM Disk 5](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-vm-disk-5.png)

### 2nd Step - Accessing the virtual machine

Double-click on your VM to start it.

![VM selection](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vm_select_screen.png)

To access the VM, use the default user.
``` bash
username: openran-br
password: openran-br
```

Inside the VM terminal, you can get its IP address by executing:
```bash
ip a | grep eth0
```

To access the VM through SSH, you can use its IP address and the default user.
```bash
ssh openran-br@<vm_ip>
```

#### Finalize the vm disk size increase

If you increased the vm disk size, consolidate the process by running the following commands:

```bash
sudo apt-get install cloud-guest-utils
```
```bash
sudo growpart /dev/sda 3
```
```bash
sudo resize2fs /dev/sda3
```
