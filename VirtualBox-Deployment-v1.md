## Deploying VM

### 1st Step - Create the virtual machine

In VirtualBox Manager, select the option Machine/New

![VM File](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vb-new-vm.png)
           

In the opened import window you can change the configuration of the Virtual Machine vCPU and memory resources.

![VM Import Screen](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/vm_import_screen.png)

Click `Finish` and wait for the VM to be created.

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

To access the VM via SSH, you can use its IP address and the default user.
```bash
ssh openran-br@<vm_ip>
```