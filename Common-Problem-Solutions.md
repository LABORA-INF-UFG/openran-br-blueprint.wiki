### E2Sim does not initialize properly
Restart all RIC Pods and reboot the VM using the following commands:

```bash
cd ~/OSC_files/ 
```

```bash
sudo bash restart_RIC.sh
```

```bash
sudo reboot
```


### Certificates expired

Make sure you have the last version of this repository. Inside `/home/openran-br/openran-br-blueprint`, execute:

```bash
git pull
```

A bash script will update all certificates. To run it, first you need to change the access to it, then execute it as sudo:
```bash
sudo chmod 755 update_certs.sh
sudo ./update_certs.sh all
```

Check if the certificates updated:

```
sudo kubeadm alpha certs check-expiration
```

The output should look like:

```bash
CERTIFICATE                EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
admin.conf                 Dec 11, 2034 15:07 UTC   9y              no      
apiserver                  Dec 11, 2034 15:07 UTC   9y              no      
apiserver-etcd-client      Dec 11, 2034 15:07 UTC   9y              no      
apiserver-kubelet-client   Dec 11, 2034 15:07 UTC   9y              no      
controller-manager.conf    Dec 11, 2034 15:07 UTC   9y              no      
etcd-healthcheck-client    Dec 11, 2034 15:07 UTC   9y              no      
etcd-peer                  Dec 11, 2034 15:07 UTC   9y              no      
etcd-server                Dec 11, 2034 15:07 UTC   9y              no      
front-proxy-client         Dec 11, 2034 15:07 UTC   9y              no      
scheduler.conf             Dec 11, 2034 15:07 UTC   9y              no 
```

Now, update the Kubernetes config files:

```bash
sudo cp /etc/kubernetes/admin.conf /home/openran-br/.kube/config
sudo cp /etc/kubernetes/admin.conf /root/.kube/config
```